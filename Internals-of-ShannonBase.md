# 1 Overview

ShannonBase is an AI/ML-empowered, open-source MySQL HTAP database. It uses AI/ML to
enhance its own analytical and autonomous capabilities, and ships a product-level
GenAI agent on top of the same server.

This page describes the server internals as implemented **on `main` for the v0.1.0
release (baseline MySQL 8.4.11 LTS, 2026-11-16)**. Older revisions of this page
described the prototype IMCS (`Cu`/`Chunk`/redo-log parsing); those classes no longer
exist. The current engine is organised around `Imcs` → `RpdTable`/`Table`/`PartTable`
→ `Imcu` → `CU`, with batch (vectorized) execution, morsel-parallel workers, native
columnar checkpoints, and binlog-based change propagation.

Main components:

| Area | Location | Purpose |
| --- | --- | --- |
| IMCS storage | `storage/rapid_engine/imcs/` | In-memory column store: tables, IMCUs, CUs, ART indexes, predicates, statistics, memory workers |
| Handler | `storage/rapid_engine/handler/` | `ha_rapid` / `ha_rapidpart`, secondary-engine registration, SQL-layer hooks |
| Optimizer | `storage/rapid_engine/optimizer/`, `cost/` | Plan IR, rewrite rules, costing, path → iterator generation |
| Executor | `storage/rapid_engine/executor/` | Batch iterators, morsel parallel execution |
| Propagation | `storage/rapid_engine/populate/`, `service/` | `CAPTURE` notifications and `COMMITTED_BINLOG` decoding |
| Recovery | `storage/rapid_engine/recovery/`, `imcs/table0persistence.*` | Native checkpoints, manifest, binlog replay |
| Resources | `storage/rapid_engine/resource_management/` | Query/operator memory grants, worker governor, I/O scheduler |
| ML / GenAI | `ml/` | Training, inference, embeddings, generation, RAG, NL2SQL |
| Autopilot | `storage/rapid_engine/autopilot/` | Self-load / self-unload policy, table importance |
| Observability | `storage/rapid_engine/monitor/`, `storage/perfschema/table_rpd_*` | Status variables, telemetry metrics, `performance_schema.rpd_*` |

# 2 Architecture

## 2.1 Before the start

Shannonbase is an AI/ML empowered open source MySQL HTAP Database, which utilizes
AI/ML to enhance the AI/ML ability of Shannonbase.

> A hybrid transaction/analytical processing (HTAP) architecture is best enabled
> by in-memory computing (IMC) techniques and technologies to enable analytical
> processing on the same (in memory) data store that is used to perform transaction
> processing. By removing the latency associated with moving data from operational
> databases to data warehouses and data marts for analytical processing, this
> architecture enables real-time analytics and situation awareness on live transaction
> data as opposed to after-the-fact analysis on stale data. IMC technologies
> support a single, low-latency-access, in-memory data store capable of processing
> high volumes of transactions.
>
> From Gartner, [HTAP-enabling In-memory Computing Technologies](https://www.gartner.com/en/information-technology/glossary/htap-enabling-memory-computing-technologies)

With these employed features, shannonbase will has autonomous tuning, workloads
predicting, auto index choice, index recommendation, selectivity estimation,
etc. (ref: a phd dissertation from UC berkeley by [Zongheng Yang](https://www2.eecs.berkeley.edu/Pubs/TechRpts/2022/EECS-2022-194.pdf) and [MySQL heatwave](https://www.oracle.com/a/ocom/docs/mysql-database-service-with-heatwave.pdf)).

In order to support analytical processing in mysql, shannonbase incorporates a
secondary engine, which is an in-memory column engine to process analytical
workloads. The secondary engine is a MySQL 8.x feature: it provides an interface
to support multi-model, heterogeneous databases, and it synchronizes data from the
primary engine (InnoDB) to the secondary engine (Rapid).

Our in-memory column store is called **Rapid**.

Rapid is based on MySQL 8.4 (currently 8.4.11 LTS). Its design goals are:

- Large Scale.
- Real Time.
- Highly Fresh Data Changes.
- Strong Data Consistency.
- Query Performance Capability.
- Single System Interface.
- Workload Isolation.

The design philosophy of ShannonBase Rapid is modularity and performance-cost
balance. Data lives only in InnoDB; Rapid is a memory-resident, columnar
representation that is *always* reconstructible from InnoDB plus the MySQL binlog.
That rule — “MySQL Analytics is an in-memory processing engine, data is only
persisted in MySQL InnoDB storage engine” — is the guideline the whole
implementation follows. Columnar checkpoints are a fast-restart cache, never the
system of record.

## 2.2 Overview of ShannonBase Rapid

ShannonBase is an integrated HTAP database that adopts hybrid row-column store
and in-memory computing. It is fully compatible with MySQL version 8.4.

In ShannonBase, the secondary engine intelligently routes TP workloads to the
primary engine (InnoDB) and AP workloads to the secondary engine (Rapid); all these
operations are based on the workload type.

The engine is layered as follows:

```
SQL layer
  parser / optimizer / executor (MySQL 8.4)
  secondary engine hooks:
    PrepareSecondaryEngine
    SecondaryEnginePrePrepareHook   (ML offload router)
    optimize_secondary_engine       (RapidOptimize)
    compare_secondary_engine_cost   (cost model)
        │  AccessPath + RowIterator
        ▼
Executor
  batch iterators, morsel workers, SIMD kernels
        │  RapidCursor / batched reads
        ▼
IMCS
  Imcs → RpdTable/Table/PartTable → Imcu → CU
  ART index · storage index · column statistics
        │
        ├─ CAPTURE / binlog        (populate/)
        ├─ native checkpoints      (recovery/)
        ├─ resource management     (res_mgmt/WorkGovernor)
        └─ autopilot               (self-load)
```

## 2.3 Query Engine

When the server receives an SQL statement, it creates parse-tree classes such as
`PT_create_table_stmt` after lexical and grammatical processing. This section
focuses on one node and explains what happens to a `SELECT` in that node.

MySQL 8.x defines a secondary-engine interface on `handlerton`. ShannonBase
registers the Rapid hton (`rapid_hton_name = "Rapid"`, `rapidpart_hton_name =
"RapidPart"`) and implements the hooks:

| Hook | ShannonBase function | Purpose |
| --- | --- | --- |
| `prepare_secondary_engine` | `PrepareSecondaryEngine` | Hard preconditions, ML offload routing, resource admission |
| `optimize_secondary_engine` | `OptimizeSecondaryEngine` → `RapidOptimize` | Build and install a Rapid plan |
| `compare_secondary_engine_cost` | `CompareJoinCost` | Rapid cost estimation during join enumeration |
| statement-level `optimize_secondary_engine()` | `sql/sql_select.cc` | Driver that calls the hton hook |

Before any cost decision, `RapidPrepareEstimateQueryCosts()` rejects statements that
can never be executed by Rapid. These checks apply even under
`USE_SECONDARY_ENGINE=FORCED`:

```cpp
if (thd->variables.use_secondary_engine == SECONDARY_ENGINE_OFF)
  return reject("use_secondary_engine set to off");

const auto isolation = thd_tx_isolation(thd);
if (isolation == ISO_READ_UNCOMMITTED || isolation == ISO_SERIALIZABLE)
  return reject("Rapid MVCC offload supports READ COMMITTED and REPEATABLE READ");

if (const char *blocker = table_offload_blocker(lex)) return reject(blocker);

if (thd->variables.use_secondary_engine == SECONDARY_ENGINE_FORCED) return false;

// Non-FORCED: fall back when propagation lags too far behind.
const auto too_much_pop = static_cast<uint64_t>(
    SHANNON_TO_MUCH_POP_THRESHOLD_RATIO * shannon_rpd_engine_cfg.pop_buff_sz_max);
if (Populate::shannon_pop_data_sz > too_much_pop)
  return reject("too much changes need to populate");

if (ML::Query_arbitrator::check_dict_encoding_projection(thd))
  return reject("dict encoding, varlen pj size, etc. not supported");
```

`table_offload_blocker()` reports per-table conditions: a table that failed
propagation and must be reloaded, a table in an unavailable/stale recovery state, and
so on. The textual reason is surfaced through `ER_SECONDARY_ENGINE` and through
`EXPLAIN` extra information (`ha_rapid::explain_extra()`).

## 2.4 Execution Engine

Rapid executes batch (columnar) pipelines, not row-at-a-time record loops. The
executor in `storage/rapid_engine/executor/iterators/` implements the standard
`RowIterator` contract, but every operator that can also serve columnar data
implements `BatchReadable`:

- `VectorizedTableScanIterator` — sequential scans, ordered index scans, two-phase
  (“condition columns first, projection later”) scans.
- `VectorizedFilterIterator` — batch predicate evaluation, encoded (dictionary /
  bit-packed) fast paths, residual restore.
- `VectorizedHashJoinIterator` — build/probe in batches, Bloom filter, bounded growth,
  rehash, spill through `ReadBatch`.
- `VectorizedNestedLoopIterator` / `BatchNestedLoop` — batched inner replay.
- `VectorizedAggregateIterator`, `VectorizedTemptableAggregateIterator` — streaming
  and hash aggregation, rollup, spill.
- `VectorizedSortIterator`, `VectorizedWindowIterator`, `VectorizedLimitIterator`,
  `VectorizedStreamIterator`, `VectorizedMaterializeIterator`,
  `VectorizedRecordIterator` (the SQL row boundary).

Two execution modes exist for the same operator tree:

1. **Serial batch pipeline** — the default for any plan that cannot be parallelized.
2. **Morsel-driven parallel** — eligible scan → filter → hash-join pipelines split
   physical row ranges into 4096-row claims handed out by `ParallelQueue`; workers
   are native OS threads with their own internal `THD` and private column buffers.
   Only the coordinator materializes SQL `Field`/`Item` results after joining all
   workers.

SIMD kernels live under `utils/SIMD*.h` and are dispatched through an ISA trait
layer; one compare layer is shared by predicate evaluation and filters.

## 2.5 Rapid, an In-Memory Column Store Secondary Engine

`ha_rapid` is a `handler` that is **only** usable as a secondary engine. It
implements the interfaces a secondary engine needs, and it deliberately rejects
writes:

```cpp
class ha_rapid : public handler {
 public:
  void set_predicate(std::unique_ptr<Imcs::Predicate> predicate);
  void set_projection(const std::vector<uint32_t> &columns);
  void set_scan_limit(ha_rows limit, ha_rows offset);
  void set_storage_index(bool use_storage_index = true);

  int rnd_next_batch(size_t batch_size,
                     std::pmr::vector<Executor::ColumnChunk> &data, size_t &read_cnt);
  int rnd_next_projected_batch(size_t capacity, ...);
  int complete_batch_projection(...);
  int index_next_batch(size_t batch_size, ..., bool reverse = false);
  std::unique_ptr<Executor::Morsel::ParallelSource> create_parallel_source(...);
  ...
 private:
  int create(const char *, TABLE *, HA_CREATE_INFO *, dd::Table *) override {
    return HA_ERR_WRONG_COMMAND;
  }
  int load_table(const TABLE &table, bool *skip_metadata_update) override;
  int unload_table(const char *db_name, const char *table_name,
                   bool error_if_not_loaded) override;
};
```

A partitioned table is served by `ha_rapidpart` (`ha_shannon_rapidpart.cc`), which
opens the parent `PartTable` and lets `RapidCursor::active_table()` point at one
partition sub-table at a time.

# 3 Internals

## 3.1 IMCS overview

`Imcs` (`imcs/imcs.h`) is a process-wide singleton holding the loaded tables:

```cpp
class Imcs : public MemoryObject {
 public:
  inline static Imcs *instance() {
    std::call_once(one, [&] { m_instance = new Imcs(); });
    return m_instance;
  }

  int create_table_memo(const Rapid_load_context *context, const TABLE *source);
  int create_parttable_memo(const Rapid_load_context *context, const TABLE *source,
                            uint64_t load_watermark);
  int load_table(const Rapid_load_context *context, const TABLE *source);
  int load_parttable(const Rapid_load_context *context, const TABLE *source);
  int unload_table(const Rapid_load_context *context, const table_id_t &table_id, ...);

  void finalize_load_statistics(const table_id_t &table_id);

  template <typename Ret = RpdTable *>
  inline Ret get_rpd_table(const table_id_t &table_id);   // raw or shared_ptr
  std::shared_ptr<RpdTable> get_rpd_table_by_name(const char *db, const char *tbl);
  template <typename Func> void for_each_table(Func &&func);
 private:
  std::shared_mutex m_table_mutex;
  std::unordered_map<table_id_t, std::shared_ptr<RpdTable>> m_rpd_tables;
  std::unordered_map<table_id_t, std::shared_ptr<RpdTable>> m_rpd_parttables;
};
```

Key properties:

- Tables are keyed by the InnoDB **table id**, not by name, so a `DROP`/re-`CREATE`
  cannot alias an old in-memory image.
- `get_rpd_table<std::shared_ptr<RpdTable>>()` exists for background tasks that
  outlive the current lock scope; the raw-pointer form requires the caller to hold
  the table metadata lock.
- `for_each_table()` snapshots the table pointers under the shared lock and invokes
  the callback *without* holding it, so long-running work cannot block unload.
- `Imcs` owns a `boost::asio::thread_pool` used by parallel load paths.

Loaders (`load_innodb`, `load_innodb_parallel`, `load_innodbpart`,
`load_innodbpart_parallel`) are selected by table kind and row-count thresholds
(`rapid_parallel_load_threshold`, `rapid_parallel_part_load_threshold`). Parallel
partition loading clones the `ha_innopart` handler per worker, gives each worker its
own `THD`/`TABLE` sharing the `TABLE_SHARE`, and reads disjoint partition sets.

## 3.2 Table layer: `RpdTable`, `Table`, `PartTable`

`RpdTable` is the abstract table view consumed by the handler, optimizer and
propagation code. `Table` is a normal table; `PartTable` is a partitioned parent
whose partitions are themselves `Table` sub-instances.

```cpp
class RpdTable : public MemoryObject {
 public:
  enum class TYPE : uint8 { UNKONWN = 0, NORAMAL, PARTTABLE };
  virtual TYPE type() const = 0;

  virtual Result<row_id_t> insert_row(const Rapid_load_context *, uchar *rowdata) = 0;
  virtual int delete_row(const Rapid_load_context *, row_id_t global_row_id) = 0;
  virtual size_t delete_rows(const Rapid_load_context *, const std::vector<row_id_t> &) = 0;
  virtual int update_row(const Rapid_load_context *, row_id_t global_row_id,
                         const std::unordered_map<uint32, RowBuffer::ColumnValue> &) = 0;
  virtual row_id_t locate_row(const Rapid_load_context *, uchar *rowdata) = 0;

  virtual std::shared_ptr<Imcu> locate_imcu(size_t imcu_id) = 0;
  virtual std::vector<std::shared_ptr<Imcu>> get_imcus() const = 0;
  virtual uint64_t count_total_rows() const = 0;
  virtual uint64_t count_visible_rows(Rapid_scan_context *) const = 0;

  Index::Index<uchar, row_id_t> *get_index(uint keynr);
  const ArtIndexDescriptor *get_art_index_descriptor(uint keynr) const;
  bool is_index_ordering_preserving(const std::string &key_name) const;

  std::shared_ptr<TablePersistenceManager> recovery_manager_shared() const;
  bool recovery_supported() const { return m_recovery_manager != nullptr; }

  void quarantine_propagation() noexcept;
  bool propagation_broken() const noexcept;

  void set_load_watermark(uint64_t w) { m_load_watermark.store(w, std::memory_order_release); }
  uint64_t load_watermark() const     { return m_load_watermark.load(std::memory_order_acquire); }

  TableMetadata &meta();
 protected:
  std::shared_ptr<Utils::MemoryPool> m_memory_pool;    // per-table sub-pool
  TableMetadata m_metadata;
  std::vector<std::shared_ptr<Imcu>> m_imcus;
  std::vector<ArtIndexDescriptor> m_art_index_descriptors;
  std::unordered_map<std::string, std::unique_ptr<Index::Index<uchar, row_id_t>>> m_indexes;
  std::shared_ptr<TablePersistenceManager> m_recovery_manager;
  std::atomic<uint64_t> m_load_watermark{0};
  std::atomic<bool> m_propagation_broken{false};
};
```

`TableMetadata` (`imcs/table0meta.h`) is the schema snapshot the engine works from:
normalized column widths, null-byte offsets/bitmasks, key parts, per-column
`FieldMetadata` (encoding, compression level, dictionary, statistics), global
counters (`total_rows`, `deleted_rows`, `version_count`), load status/type and access
counts used by the autopilot.

Two details matter for correctness:

- `active_rows()` = `total_rows - deleted_rows`; it is a metadata estimate only.
  Visibility decisions always go through the transaction/ReadView path
  (`count_visible_rows()`), because a deleted row can still be visible to an older
  snapshot.
- `m_load_watermark` records the change-id high-water of the load that populated the
  table. Propagation drops records at or below it: those rows were already read from
  InnoDB by the load, so re-applying them would duplicate them. `0` means “not
  populated by a load” and never skips.

### Partitioned tables

`PartTable::build_partitions()` builds one sub-`Table` per partition and publishes
each as soon as it exists; loaders fill them through `get_partition()`. Each
sub-table carries the parent's load watermark.

## 3.3 IMCU

An IMCU (In-Memory Compression/Column Unit) is the unit of row addressing, MVCC
bookkeeping, statistics, and checkpointing. One IMCU holds
`TableMetadata::rows_per_imcu` rows (default `SHANNON_ROWS_IN_CHUNK = 81920`), and
every column of those rows lives in one `CU`.

```cpp
struct SHANNON_ALIGNAS imcu_header_t {
  uint32 imcu_id{0};
  row_id_t start_row{0};                 // global start row id
  row_id_t end_row{0};                   // global end row id (exclusive)
  size_t capacity{0};
  std::atomic<size_t> current_rows{0};   // slots allocated (writer cursor)

  std::unique_ptr<bit_array_t> del_mask;                 // shared delete bitmap
  std::vector<std::unique_ptr<bit_array_t>> null_masks;  // per column
  std::unique_ptr<TransactionJournal> txn_journal;       // metadata only
  std::unique_ptr<StorageIndex> storage_index;           // zone maps per column
  std::unique_ptr<RowDirectory> row_directory;           // optional

  std::atomic<uint64> insert_count{0}, update_count{0}, delete_count{0};
  Transaction::ID min_trx_id{Transaction::MAX_ID}, max_trx_id{0};
  uint64 min_scn{UINT64_MAX}, max_scn{0};
  size_t version_count{0};
  double delete_ratio{0.0};
  enum Status { ACTIVE, READ_ONLY, COMPACTING, TOMBSTONE };
  std::atomic<Status> status{ACTIVE};
};
```

### Publication frontier

A row slot is reserved by `allocate_row_id()` *before* its cells are written, so a
reader bounded by `current_rows` could observe a half-applied row. Reads are instead
bounded by `PublishFrontier`:

```cpp
/**
  Readers may only see a *contiguous* prefix: rows [0, published()) are complete.
  complete(slot) sets the slot's ready bit and then advances the frontier over the
  run of ready slots that starts at the frontier. The release/acquire pair on the
  ready bits carries the row's data.
*/
class PublishFrontier {
 public:
  size_t published() const;
  void complete(size_t slot);          // DML path
  void publish_all(size_t rows);       // snapshot restore only
  void reset();
};
```

`Imcu::complete_row(local_row_id)` is the only way a DML row becomes visible;
`set_current_rows(n)` is used by snapshot restore, where every row is complete by
construction.

### Locking

- `m_header_mutex` protects the header (delete/null masks, counters, statistics).
- `mutation_mutex` is the DML/checkpoint barrier. Every DML mutation holds it
  **exclusively for its whole duration**, so a rollback can never pop a version
  created by a concurrent DML, and a checkpoint sees one logical cut.
- Column data has its own `CU` lock; scans copy normalized bytes under the IMCU
  mutation lock, then release it before joins/aggregation/spill.

### Tombstones and the `delete_count` invariant

`delete_count == 0` is used as proof that no `del_mask` bit is set, which enables the
O(1) whole-IMCU visibility fast path (`is_fully_visible()`). Therefore **every**
`del_mask` setter must move the counter: `set_tombstone_locked()`,
`add_tombstones_locked()` (transaction abort), replay of a committed delete, and
`deserialize()` (which rebuilds the counter from `del_mask->count_ones()` because the
counter itself is not serialized).

## 3.4 Column unit (CU)

`CU` (`imcs/cu.h`) stores one column of one IMCU. Its header keeps the owning IMCU,
the column descriptor, and a zone map:

```cpp
struct CUFieldDesc {
  Field *src_field{nullptr};
  enum_field_types type{MYSQL_TYPE_NULL};
  enum_field_types storage_type{MYSQL_TYPE_NULL};   // real_type(), for ENUM/SET
  bool nullable{false};
  size_t pack_length{0};
  size_t normalized_length{0};                      // IMCS slot width
  const CHARSET_INFO *charset{nullptr};

  Compress::ENCODING_TYPE encoding{Compress::ENCODING_TYPE::NONE};
  Compress::COMPRESS_LEVEL compression_level{...};
  std::shared_ptr<Compress::Dictionary> dictionary;
};

struct SHANNON_ALIGNAS CU_header {
  Imcu *owner_imcu{nullptr};
  uint32 column_id{0};
  CUFieldDesc field_desc;
  std::atomic<double> min_value{DBL_MAX};
  std::atomic<double> max_value{std::numeric_limits<double>::lowest()};
  std::atomic<double> sum{0};
};
```

Data lives in a pool-allocated buffer of `capacity * normalized_length` bytes.
`normalized_length` is the internal representation width, not MySQL's
`pack_length()`: string columns store a 4-byte dictionary id, while fixed-width
integers store their value. Callers that need a full MySQL record image must use the
`ColumnChunk(Field*, size, field_width)` constructor instead.

### MVCC in a CU

Updates do not page out to an undo log. `CU::update()` writes the new value and
appends a before-image to `ColumnVersionManager`; `get_visible_cell()` resolves a
cell for a reader by checking `InnoDB ReadView` visibility of the creator
transaction, then falls back to the version chain if the current image is newer than
the reader. `commit_transaction()` finalizes before-images, `rollback_update()`
restores the head image without creating a new version, and
`purge_versions(min_active_scn)` reclaims versions no snapshot can reach.

### Serialization

`CU::serialize()` produces a self-describing, CRC-32C-protected image
(`CU_SERIAL_MAGIC = 0x55484353`, `CU_FORMAT_VERSION = 2`):

```
magic | version | flags | column_id | field_type | encoding | compress_algo | reserved
pack_length | normalized_length | original_data_size | row_count
zone map (min/max/sum)
data payload (payload_size, payload)
bit-packed section   (when CU_FLAG_BITPACKED: bit_width, bias)
dictionary           (when CU_FLAG_HAS_DICT: entry_count, entries)
version journal      (when CU_FLAG_HAS_VERSIONS: row_id, txn_id, scn, val)
varlen values        (when CU_FLAG_HAS_VARLEN: row_id, length, data)
CRC-32C
```

Flags: `CU_FLAG_COMPRESSED 0x01`, `CU_FLAG_HAS_DICT 0x02`,
`CU_FLAG_HAS_VERSIONS 0x04`, `CU_FLAG_HAS_VARLEN 0x08`, `CU_FLAG_BITPACKED 0x10`.

Deserialization validates sizes, enum values and cross-field relations **before**
allocating (payload ≤ original size, row_count × slot width = original size,
dictionary/varlen caps, `MAX_CU_SNAPSHOT_SIZE`). Format version 1 blobs are rejected
by version because every compressed stripe layout changed when LZ4/Zlib payloads
gained a 4-byte original-length prefix.

### Variable-length data

`VarlenDataPool` (`imcs/varlen0data.h`) keeps BLOB/TEXT/JSON/VECTOR payloads outside
the slot. A slot stores a `VarlenReference` (block id, offset, length);
`get_data_ptr()` returns a `VarlenReadGuard` (shared lock), never a bare pointer.
Large payloads are retired and reclaimed in blocks; `retire()` is idempotent, and
`live_allocations == 0` drives block reclamation.

## 3.5 Encoding, compression and the local dictionary

Encoding is chosen **per column** from the column comment at load time:

```cpp
std::regex column_encoding_patt(
    "RAPID_COLUMN\\s*=\\s*ENCODING\\s*=\\s*(SORTED|VARLEN|BITPACK)",
    std::regex_constants::nosubs | std::regex_constants::icase);
```

```sql
CREATE TABLE t (
  id     BIGINT PRIMARY KEY,
  city   VARCHAR(32) COMMENT 'RAPID_COLUMN=ENCODING=SORTED',
  doc    TEXT        COMMENT 'RAPID_COLUMN=ENCODING=VARLEN',
  qty    INT         COMMENT 'RAPID_COLUMN=ENCODING=BITPACK'
) SECONDARY_ENGINE=RAPID;
```

`Compress::ENCODING_TYPE { NONE, SORTED, VARLEN, BITPACK }` is persisted as a
`uint8` in the CU header and in column metadata, so values are **appended, never
inserted**.

String columns (except off-page blobs, ENUM and SET) get a `Compress::Dictionary`:
`CU::write()` hands the value to `Dictionary::store(data, len, encoding)`, which
compresses it with the column's algorithm and returns a 4-byte id; the slot keeps
that id, and reading resolves it back to text. `Dictionary::order_ranks()` optionally
provides collation-correct ordering ranks (bounded to 65536 slots / 8 MiB of decoded
text) so that MIN/MAX and comparison masks can work on ids without assuming
insertion order.

CU blocks are compressed with LZ4 first, then ZSTD level 3, and are left
uncompressed when neither saves at least 10%. `compress()` refuses an already
compressed CU and a bit-packed CU.

## 3.6 Bit-packed integer columns

`Compress::BitPackedColumn` (`compress/bitpack.{h,cpp}`) stores a fixed-width integer
column as a value-biased bit stream:

- `WidthFor(min, max)` returns 1..32 bits, or 0 when the domain needs more than 32
  bits (the column then stays canonical).
- `CU::pack(row_count)` scans the canonical slots for `[min, max]` over non-NULL
  rows, builds the stream in a temporary buffer, copies it over `m_data`, and
  re-attaches `m_packed`.
- `m_packed.valid()` — not the encoding tag — is the runtime switch: a tagged column
  is canonical until `pack()` runs.
- A write that leaves the domain **unpacks** the column first; it never silently
  produces a wrong code. NULL values write no code at all (the null mask hides the
  stale code).
- `pack()` refuses a CU with update history (`has_any_version()`), so `UPDATE`
  effectively unpacks; `garbage_collect()` re-packs once the versions are purged.

Packing is triggered by `Imcu::update_storage_index()`, which runs right after a load
in `Imcs::finalize_load_statistics()`. The packed stream is persisted
(`CU_FLAG_BITPACKED` + `bit_width`/`bias` section) and restored by
`restore_snapshot()`.

Execution fast paths:

- `Simple_Predicate::integer_range()` maps `=, <, <=, >, >=, BETWEEN` to one clamped
  interval; `CU::match_value_range()` → `BitPackedColumn::MatchValueRange` matches on
  packed words.
- `CU::decode_packed_range()` decodes a contiguous batch into the scan context's
  scratch buffer, so the scan does not go through `get_visible_cell()` per row.
- A consumer can ask for a **reduction** instead of values
  (`ColumnChunk::set_reduce_mask()` with `kCount`/`kSum`/`kMinMax`); the producer
  fills `PackedReduction` (rows, non-NULL count, `__int128` sum, min/max) and skips
  materializing the column.

Instrumentation counters: `cu_bitpacked_columns_total`,
`query_bitpacked_predicate_rows_total`, `query_bitpacked_unpack_rows_total`,
`query_bitpacked_aggregate_rows_total`. They are internal
(`RapidMonitor::Metrics`), exported through the telemetry metrics service
(`rapid.bitpack.*`) and printed per statement in debug builds as `RAPID_STATS`;
they are not SQL status variables.

## 3.7 Storage index and column statistics

Every IMCU automatically builds In-Memory Storage Indexes — per-column zone maps used
to skip IMCUs that cannot match a predicate:

```cpp
class StorageIndex {
  struct ColumnStats {
    std::atomic<double> min_value, max_value, sum, avg;
    std::atomic<size_t> null_count;
    std::atomic<bool>   has_null;
    std::atomic<size_t> distinct_count;   // HyperLogLog estimate
    std::string min_string, max_string;   // non-atomic, guarded by m_string_mutex
    bool has_string_seen;
    std::vector<double> histogram;
  };
 public:
  bool can_skip_imcu(const std::vector<std::unique_ptr<Predicate>> &) const;
  bool can_skip_imcu_locked(...) const;     // caller already holds the mutation lock
  double estimate_selectivity(const std::vector<Predicate> &) const;
  void invalidate_pruning();                // UPDATE/DELETE makes zones non-conservative
};
```

Rules:

- `can_skip_imcu_locked()` exists because `std::shared_mutex` is not reentrant: a
  caller that already holds the IMCU mutation lock must not re-acquire it shared.
- Any UPDATE/DELETE/rollback calls `invalidate_pruning()`; a zone map that is no
  longer conservative must not prune.
- `NOT_EQUAL` prunes only when `null_cnt == 0 && min == max == target`.

Table-level `ColumnStatistics` (`imcs/col0stats.h`) adds what the optimizer needs:
equi-height histograms, HyperLogLog NDV, reservoir samples and quantiles. Counters
use a seqlock (`BasicStats::version`; odd means a writer is in progress) and
`finalize()` retries until the version is stable. `AVG` uses a non-NULL denominator;
an all-NULL column reports “unavailable”, not 0.

## 3.8 ART index

Rapid does not reuse InnoDB's B-trees. Each MySQL key becomes an Adaptive Radix Tree
(`imcs/index/art/`), wrapped by `Index::Index<uchar, row_id_t>` and described by an
`ArtIndexDescriptor` compiled from `TABLE::key_info` at load/open time.

### Key encoding

`RapidKeyCodec` frames each logical key part so that multipart-prefix equality is
unambiguous and, when every part is order-preserving, MySQL range semantics survive:

```
ASC:  [NULL=00 | NONNULL=01] [01,b0] [01,b1] ... [00]
DESC: bitwise NOT of the complete ASC part
```

Each key part is compiled with one of three codecs:

| Mode | Used for | Effect |
| --- | --- | --- |
| `KEY_IMAGE` | types without a proven order-preserving byte image | equality only |
| `SORTABLE_VALUE` | numeric/decimal, normalized for lexicographic order | range capable |
| `COLLATION_WEIGHT` | strings via `strnxfrm()` | range capable under the collation |

`ArtKeyMode::ORDERED` is only advertised when every part qualifies; otherwise the key
is `EXACT` and `is_index_ordering_preserving()` returns false, which switches the
handler to point lookups only. Unknown metadata fails closed.

### Concurrency

```cpp
struct Art_tree {
  ArtNodePtr root;                 // shared_ptr node tree
  std::atomic<size_t> size{0};
  // Bumped (under the exclusive lock) by every mutation. A cursor that released the
  // shared lock between steps compares it to detect a stale path and re-seeks by key.
  std::atomic<uint64_t> version{0};
  mutable std::shared_mutex tree_mutex;
};
```

- Writers take `tree_mutex` exclusively; readers take it shared for a descent.
- `MAX_PREFIX_LEN = 16`: path compression beyond 16 bytes keeps the true
  `partial_len` and falls back to a leaf key probe.
- `ART_try_insert()` reports `INSERTED | DUPLICATE | REPLACED | REJECTED`, which the
  index build and load must check — `ART_insert()`'s `nullptr` is ambiguous (it is
  also the “key was new” answer).
- `ART_move_value()` moves a value atomically under one lock, so an index-swap on
  UPDATE is never observed as “under neither key”; it is idempotent for replays.
- `ARTIterator` pins the tree version; when it changes, `resume()` re-seeks.

## 3.9 Scan path: `RapidCursor`

`RapidCursor` (`imcs/table0view.h`) is the single scan object behind both the row and
batch handler interfaces. It owns the IMCU reader pins, the column chunks, the
predicates, the projection and the scan limit/offset.

```cpp
class RapidCursor : public MemoryObject {
 public:
  int open();   // resolve the table, acquire reader pins
  int close();
  int init();   // bind to the THD ReadView, build buffers, reset state
  int end();    // release cursor state and pins
  void reset_scan();               // rewind without touching the transaction

  int next(uchar *buf);            // row path
  int next(size_t batch_size, std::pmr::vector<ColumnChunk> &data, size_t &read_cnt);

  int next_projected(size_t capacity, std::pmr::vector<ColumnChunk> &chunks,
                     size_t &rows, const std::vector<uint32_t> &projection);
  int complete_projection(std::pmr::vector<ColumnChunk> &chunks,
                          const std::pmr::vector<uint32_t> &selection);

  int index_read(uchar *buf, const uchar *key, uint key_len,
                 ha_rkey_function find_flag, bool navigation = false);
  int index_next_batch(size_t batch_size, ..., bool reverse = false);

  CU *reduce_column_cu(uint32 col, row_id_t global_rowid) const;
  bool column_packed_from(uint32 col, size_t from_imcu) const;
};
```

Scan semantics that matter:

- `init()` follows a fixed order that is a correctness requirement, not an
  optimization: **(1)** acquire the exact primary InnoDB `ReadView`, **(2)** capture
  the table's current propagation watermark, **(3)** trigger propagation and wait
  only for that watermark, **(4)** start the scan. Capturing the watermark before
  the ReadView would let a primary transaction commit in between: the new ReadView
  could see it while Rapid had not been required to materialize it. The watermark is
  deliberately not re-captured while waiting — changes enqueued after that point
  cannot become visible in the already-fixed ReadView, so chasing them would only
  starve analytical queries under continuous OLTP traffic.
- All scan paths use the pinned `m_scan_imcus` snapshot; they never re-resolve an
  IMCU mid-scan, which would bypass the reader-pin/compaction protocol.
- Every entry point zeroes its row counter before returning `HA_ERR_END_OF_FILE`, so
  EOF never carries rows.
- An index scan materializes rows in ART key order. Per-row materialization is
  retained for ordered scans because grouping IMCUs with a `std::map` would reorder
  rows and break the ordering contract.
- `HA_READ_BEFORE_KEY` is always `(-∞, search_key)` and must not depend on the
  handler's end range.
- Index rollback removes a **value** (`Index::remove(key, key_len, &rowid,
  sizeof(rowid))`), never a whole key: duplicate secondary keys map to many row ids.

### Two-phase read

A filter directly above an eligible table scan first asks only for its condition
columns (`next_projected()`), keeping the physical row ids of the rows that pass.
`complete_projection()` then gathers the missing columns for exactly those rows, in
the same scan context and ReadView. The two calls are synchronous; no other read or
cursor repositioning may occur between them. A rejected preflight returns
`HA_ERR_WRONG_COMMAND` only when nothing was produced, which lets the caller fall back
to an ordinary selected-batch read.

## 3.10 Load/Unload

The user-facing syntax is the standard MySQL secondary-engine syntax:

```sql
CREATE TABLE orders (
  id   BIGINT NOT NULL AUTO_INCREMENT,
  city VARCHAR(32) COMMENT 'RAPID_COLUMN=ENCODING=SORTED',
  qty  INT,
  PRIMARY KEY (id)
) ENGINE=InnoDB SECONDARY_ENGINE=RAPID;

ALTER TABLE orders SECONDARY_LOAD;     -- load into Rapid
ALTER TABLE orders SECONDARY_UNLOAD;   -- drop the in-memory image
```

`ALTER TABLE ... SECONDARY_LOAD` takes `MDL_EXCLUSIVE` on the table in the SQL layer
(`sql/sql_table.cc: mysql_secondary_load_or_unload`), so no concurrent DML/query/DDL
can touch it during the load.

`ha_rapid::load_table()` then runs these steps:

1. `check_loadable()`:
   - the table must not already be loaded;
   - it must have a primary key;
   - every column not marked `NOT SECONDARY` must have a supported type.
2. `Populator::prepare_load()` captures the propagation state/watermark the load
   will start from.
3. A `Rapid_load_context` is created with `m_oper = LOAD`, the statement's InnoDB
   transaction, and a freshly allocated SCN.
4. `Imcs::load_table()` creates the table memo (and, when recovery is enabled,
   re-initializes the notification epoch), then scans the InnoDB table under
   `READ COMMITTED` — so only committed rows are visible — using the parallel
   reader when the row count exceeds `rapid_parallel_load_threshold`, a primary key
   exists, and the resource governor is not in a limiting mode. Rows are written
   into the CUs, ART indexes are built, and the load watermark is stamped.
5. `finalize_load_statistics()` finalizes `ColumnStatistics`, refreshes storage
   indexes and packs `BITPACK` columns.
6. The `RapidShare` is registered in `shannon_loaded_tables`. After a successful
   load with recovery enabled, the notification tracker starts from the current
   `BinlogPosition`, which is the boundary a later checkpoint will certify.
7. `Populator::start()` starts change propagation.

A reload of an already-loaded table is rejected (`already loaded`); the supported way
to rebuild an image is `SECONDARY_UNLOAD` followed by `SECONDARY_LOAD`.
`ha_rapidpart` additionally accepts `SECONDARY_LOAD PARTITION (...)`, which is the
only SQL way to re-run a load for selected partitions.

`SECONDARY_UNLOAD` first stops propagation for the table
(`Populator::unload(table_id)`), then destroys the IMCUs, removes the
`performance_schema.rpd_columns` rows, erases the `shannon_loaded_tables` entry and
notifies the mirror registry.

The `NOT SECONDARY` column attribute keeps a column out of Rapid entirely:

```sql
CREATE TABLE t (id INT PRIMARY KEY, payload JSON NOT SECONDARY)
  SECONDARY_ENGINE=RAPID;
```

## 3.11 Storage interface of Rapid

`ha_rapid` serves the SQL layer through two families of methods:

| Path | Methods |
| --- | --- |
| Row access | `rnd_init`, `rnd_next`, `rnd_end`, `rnd_pos`, `position` |
| Batch access | `rnd_next_batch`, `rnd_next_projected_batch`, `complete_batch_projection` |
| Index access | `index_init`, `index_read`, `index_read_last`, `index_next`, `index_next_same`, `index_prev`, `index_first`, `index_last`, `index_next_batch` |
| Ranges | `read_range_first`, `read_range_next`, `records_in_range` |
| Statistics | `records`, `info`, `scan_time`, `index_flags` |
| Load/unload | `load_table`, `unload_table` |
| EXPLAIN | `explain_extra()` (returns the rewritten plan description) |

```cpp
handler::Table_flags ha_rapid::table_flags() const {
  ulong flags = HA_READ_NEXT | HA_READ_PREV | HA_READ_ORDER |
                HA_READ_RANGE | HA_KEYREAD_ONLY;
  return flags;
}
```

`index_flags()` is per index and fail-closed: it returns 0 for a partitioned
table (partitioned Rapid index execution is not implemented yet), for an index
without a compiled ART descriptor, or when the ART is missing. Ordered flags
(`HA_READ_PREV | HA_READ_ORDER | HA_READ_RANGE`) are added only when the
descriptor reports `supports_ordered_access()`, and the result is intersected with
the primary handler's flags.

Rapid does not implement handler-level Index Condition Pushdown
(`HA_DO_INDEX_COND_PUSHDOWN` is not advertised and `idx_cond_push()` is not
overridden). Predicates are instead translated into `Imcs::Predicate` objects and
pushed into the scan by the optimizer's `PredicatePushDown` rule (§6.3), where they
are evaluated per batch against the CUs.

`records()` is a **result-producing** path, not a cost estimate: `SELECT COUNT(*)`
becomes `AccessPath::UNQUALIFIED_COUNT` → `UnqualifiedCountIterator` →
`ha_records()` → `ha_rapid::records()`. It therefore binds the statement snapshot and
waits for the propagation watermark, so committed-but-not-yet-applied DML cannot make
the count short. `records_in_range()` remains an estimate and may delegate to the
primary handler.

# 4 AutoML

## 4.1 System procedures, `sys.ml_xxx`

In `${source_code_dir}/scripts/sys_schema/procedures` we ship the HeatWave-compatible
ML and GenAI routines. They are installed into `sys` during initialization.

| Routine | Kind | Purpose |
| --- | --- | --- |
| `sys.ML_TRAIN` | procedure | Train a model from a labeled table |
| `sys.ML_MODEL_LOAD` / `ML_MODEL_UNLOAD` | procedure | Load/unload a model into the session |
| `sys.ML_MODEL_IMPORT` / `ML_MODEL_EXPORT` | procedure | Move a model in/out of a model catalog |
| `sys.ML_MODEL_ACTIVE` | procedure | List active models |
| `sys.ML_SCORE` | procedure | Score a model on a table (accuracy, etc.) |
| `sys.ML_PREDICT_TABLE` | procedure | Batch prediction into a table |
| `sys.ML_EXPLAIN` / `ML_EXPLAIN_TABLE` | procedure | Explanation for a table |
| `sys.ML_EMBED_TABLE` | procedure | Batch embedding into a table |
| `sys.ML_GENERATE_TABLE` | procedure | Batch LLM generation into a table |
| `sys.ML_RAG` / `ML_RAG_TABLE` | procedure | Retrieval-augmented generation |
| `sys.ML_RETRIEVE_SCHEMA_METADATA` | procedure | Schema metadata used by NL↔SQL |
| `sys.nl_sql` | procedure | Natural language → SQL (optionally executed) |

Example — `sys.ML_TRAIN` wraps the native function and manages the per-user catalog
schema:

```sql
DROP PROCEDURE IF EXISTS sys.ml_train;
DELIMITER $$

CREATE PROCEDURE sys.ml_train (
        IN in_table_name VARCHAR(64), IN in_target_name VARCHAR(64),
        IN in_option JSON, IN in_model_handle VARCHAR(64))
    COMMENT '
Description
-----------
Run the ML_TRAIN routine on a labeled training dataset to produce a trained model.
Parameters
-----------
in_table_name     fully qualified training table
in_target_name    ground-truth column (required for supervised tasks)
in_option         JSON: task, and model/training parameters
in_model_handle   user variable that receives the model handle
Example
-----------
mysql> SET @iris_model = \'iris_manual\';
mysql> CALL sys.ML_TRAIN(\'ml_data.iris_train\', \'class\',
          JSON_OBJECT(\'task\', \'classification\'), @iris_model);
'
    SQL SECURITY INVOKER
    NOT DETERMINISTIC
    CONTAINS SQL
BEGIN
    SELECT SUBSTRING_INDEX(CURRENT_USER(), '@', 1) INTO v_user_name;
    SET v_sys_schema_name = CONCAT('ML_SCHEMA_', v_user_name);
    -- creates ML_SCHEMA_<user>.MODEL_CATALOG when missing
    -- validates table/column existence, then:
    SELECT ml_train(in_table_name, in_target_name, in_option, in_model_handle)
      INTO v_train_obj_check;
END$$
DELIMITER ;
```

`MODEL_CATALOG` stores `MODEL_HANDLE`, `MODEL_OBJECT`, owner, target column, training
table, task, column names, explanation and metadata; model objects are chunked when
they exceed the row size.

## 4.2 System SQL functions

The SQL surface is a set of native `Item` functions. They are registered in
`sql/item_create.cc`:

```cpp
{"ML_MODEL_ACTIVE",         SQL_FN_ODD(Item_func_ml_active, 1, 2)},
{"ML_MODEL_TRAIN",          SQL_FN_V_LIST(Item_func_ml_train, 5, 6)},
{"ML_SESSION_IN_TRANSACTION", SQL_FN(Item_func_ml_session_in_transaction, 0)},
{"ML_MODEL_LOAD",           SQL_FN(Item_func_ml_model_load, 1)},
{"ML_MODEL_UNLOAD",         SQL_FN(Item_func_ml_model_unload, 1)},
{"ML_MODEL_IMPORT",         SQL_FN(Item_func_ml_model_import, 3)},
{"ML_MODEL_SCORE",          SQL_FN_V_LIST(Item_func_ml_score, 5, 6)},
{"ML_MODEL_PREDICT_ROW",    SQL_FN_ODD(Item_func_ml_predicte_row, 3, MAX_ARGLIST_SIZE)},
{"ML_MODEL_PREDICT_TABLE",  SQL_FN_V_LIST(Item_func_ml_predicte_table, 3, 4)},
{"ML_MODEL_EXPLAIN",        SQL_FN_V_LIST(Item_func_ml_explain, 3, 4)},
{"ML_MODEL_EXPLAIN_ROW",    SQL_FN_V_THD(Item_func_ml_explain_row, 2, 3)},
{"ML_MODEL_EXPLAIN_TABLE",  SQL_FN_V_LIST(Item_func_ml_explain_table, 3, 4)},
{"ML_MODEL_EMBED_ROW",      SQL_FN_V_LIST(Item_func_ml_embed_row, 1, 2)},
{"ML_MODEL_EMBED_TABLE",    SQL_FN_V_LIST(Item_func_ml_embed_table, 2, 3)},
{"ML_MODEL_GENERATE",       SQL_FN_V_LIST(Item_func_ml_generate, 1, 2)},
{"ML_MODEL_GENERATE_TABLE", SQL_FN_V_LIST(Item_func_ml_generate_table, 2, 3)},
{"ML_MODEL_LIST",           SQL_FN_V_THD(Item_func_ml_model_list, 0, 0)},
```

Implementations live in `sql/item_func.cc` / `item_strfunc.h` / `item_json_func.h`
and call into the `ml/` module:

| Module | Class(es) | Notes |
| --- | --- | --- |
| `ml/auto_ml.*` | `Auto_ML` | Catalog, model lifecycle, routing to algorithms |
| `ml/ml_classification.*`, `ml_regression.*` | classification/regression | LightGBM and ONNX models |
| `ml/ml_anomaly_detection.*`, `ml_forecasting.*`, `ml_recommendation.*`, `ml_topic_modeling.*` | task handlers | `task` option selects them |
| `ml/ml_embedding.*` | `ML_embedding_row`, `ML_embedding_table` | sentence-transformers (`all-MiniLM-L12-v2`, `multilingual-e5-small`) |
| `ml/ml_generate.*` | `ML_generate_row`, `ML_generate_table` | LLM generation with masking |
| `ml/ml_explanation.h` | explanation models | `ML_EXPLAIN*` |
| `storage/rapid_engine/ml/query_arbitrator.*` | `Query_arbitrator` | Offload decision (see §6.2) |
| `ml/infra_component/*` | tokenizer, MiniLM, `TextGenerator` (ONNX), `OllamaGenerator`, `PIIDetector`, model detector, KV cache | Runtime pieces |

## 4.3 Model catalog and lifecycle

- A model is identified by a **handle** (a session variable name) and stored as a
  row (or chunked rows) in `ML_SCHEMA_<user>.MODEL_CATALOG`.
- `ML_MODEL_LOAD` makes a handle usable in the session; the batched-predict path
  caches the booster, so repeated predictions do not reload the model.
- `ML_MODEL_IMPORT` / `ML_MODEL_EXPORT` move models between catalogs and files;
  non-ASCII model paths are supported.
- `ML_MODEL_ACTIVE` lists loaded/active models in the current session.
- ONNX Runtime selects CPU or GPU at load time from the host probe; the packaged
  runtime is required and covers generation, embeddings, PII detection and the
  query-routing classifier.
- `ML_SESSION_IN_TRANSACTION()` exists so callers (and the agent) can check whether
  a session is inside an explicit transaction before running catalog DDL.

# 5 Populating the changes from InnoDB to Rapid

As an HTAP database, ShannonBase must populate changes from InnoDB to Rapid in
real time. Rapid is not fed by its own row WAL: the **source of truth is the MySQL
binlog**, and the capture path is a pre-commit notification.

## 5.1 Two propagation modes

```sql
SHOW VARIABLES LIKE 'rapid_change_propagation_mode';   -- CAPTURE | COMMITTED_BINLOG
```

| Mode | Producer | Visibility |
| --- | --- | --- |
| `CAPTURE` (default) | InnoDB DML notify hooks (`NotifyAfterInsert/Update/Delete`) hand over row images before commit; the worker applies them and the source transaction outcome decides commit or undo | Lowest latency, uses the source transaction's ReadView |
| `COMMITTED_BINLOG` | A background binlog reader decodes **committed** source transactions and produces the same row-image records | Reads only committed data; requires a usable binlog configuration (`binlog_order_commits=ON`, etc.) |

Both produce `Source::COPY_INFO` row images and are distinguished by
`CopyInfoRecord::mode` (`CopyInfoMode::NOTIFICATION` or `COMMITTED_BINLOG`). The mode
cannot be switched while tables are loaded or propagation is active
(`rpd_change_propagation_mode_validate()`), and the legacy
`rapid_propagation_mode` (`DIRECT_NOTIFICATION` / `REDO_LOG_PARSE` / `HYBRID`) is kept
only as a deprecated selector.

Nothing here depends on parsing InnoDB redo for correctness; notifications and
transaction outcomes are volatile, so a restart always either restores a checkpoint
plus binlog replay or reloads from InnoDB (§11).

## 5.2 Capture path

```cpp
/**
 * @brief Stamp the transaction identity on a change record and enqueue it for the
 *        population worker.
 *
 * The record leaves this call carrying the real primary InnoDB creator id and
 * commit_scn == 0, i.e. it enters Rapid MVCC as an ACTIVE notification version;
 * the outcome published on primary COMMIT/ROLLBACK is what finalizes it.
 */
int EnqueueCopyInfo(THD *thd, change_record_buff_t &&record);
```

Flow:

1. `NotifyAfterInsert` / `NotifyAfterUpdate` / `NotifyAfterDelete`
   (`ha_shannon_rapid.cc`) build a `change_record_buff_t` from the row images. UPDATE
   capture carries both old and new images, plus off-page BLOB bytes; a detached
   pre-image blob that is missing fails the record instead of building a key from
   freed memory. A partitioning-column UPDATE becomes delete-old-partition +
   insert-new.
2. `RegisterCopyInfoParticipant(thd)` registers Rapid as a statement (and, for an
   explicit transaction, a final transaction) participant.
3. `EnqueueCopyInfo()` stamps the InnoDB creator transaction id and pushes the record
   into the sharded ring buffer.

The buffer is not one global `unordered_map` any more. It is a set of shards
(`POP_SHARD_COUNT = 16`), each with its own lock/queue, plus an atomic byte counter
for the lag threshold used by the offload decision.

## 5.3 Source transaction outcomes

Rapid cannot apply a pre-commit image and call it done: the source transaction may
still roll back. `SourceTxnTracker` (`populate/log_dml_notification.h`) owns that
handshake:

```cpp
class SourceTxnTracker final : public TransactionSubscriber {
 public:
  enum class Outcome : uint8_t { ACTIVE = 0, COMMITTED, ABORTED };

  Registration register_change(THD *thd, table_id_t table_id);
  Outcome get_outcome(Transaction::ID txn_id, uint64_t *commit_scn = nullptr);
  void finalize_committed();

  void on_transaction_commit(THD *thd, const BinlogPosition &position);
  void on_transaction_rollback(THD *thd) override;
  void quarantine_partial_rollback(THD *thd, const char *reason);
};
```

- Synchronous state is keyed by `THD` while the statement/transaction is active;
  asynchronous state is keyed by the captured InnoDB writer transaction id and may
  outlive the THD-local `Transaction` facade.
- A worker resolves the race explicitly: if the source already committed, the
  record is applied and published; if it rolled back, the record is dropped.
  Commit/rollback-wins-the-race outcomes are handled in `CopyInfoParser::apply_change()`.
- `ROLLBACK TO SAVEPOINT` is a partial undo with no per-operation information in
  `COPY_INFO`, so the table is quarantined
  (`TransactionManager::quarantine_partial_rollback`) and queries fail with
  “table has failed DML propagation and must be reloaded” until it is reloaded.
- A failed post-commit Rapid write can never undo a committed source transaction.
  It may only make the in-memory image unusable, which is why the table is fenced
  instead of the source commit being failed.

## 5.4 Queue, workers, change ids and watermarks

`Populator` (`populate/log_populate.*`) owns the propagation threads:

- `PopulatorImpl::write_impl()` is the ingestion entry; it returns early when no
  table is loaded.
- Workers are woken by new records or by a timer; each worker takes a batch, applies
  it through `CopyInfoParser::apply_change()`, and reports the handled change id.
- **Change ids are process-global.** A re-created per-table buffer restarts its
  enqueued/applied counters at 0, so a captured `required_change_id` from an old
  buffer generation is unreachable. Waiters must also check `Populator::active()` or
  they spin forever once propagation stops.
- A reader that must see all committed changes (a `COUNT(*)`, a query after
  `SECONDARY_LOAD`, an unload) waits on `wait_table_applied_for(table_id,
  required_change_id, wait_ms, buffer_generation)` and treats `BROKEN`/`GONE` as a
  fence, not as “done”.
- The load watermark (§3.2) makes a load idempotent with respect to queued records.

Status surfaces for this machinery: the SQL-visible `rapid_change_propagation_status`,
`rapid_pop_tables_in_progress` and `rapid_pop_data_remaining_bytes` (bytes still in
the ring), plus the internal monitor metrics `pop_data_remaining_bytes` and
`worker_pending_bytes` (bytes a worker has claimed but not yet swapped out) in
`RapidMonitor::Metrics`.

## 5.5 Applying a change

`CopyInfoParser` converts a change record into IMCS operations:

- `parse_and_apply_insert()` → `Table::insert_row()`.
- `parse_and_apply_update()` → `Table::update_row()` with only the changed
  columns. ART maintenance for a touched key is **candidate-based**, not
  remove-then-insert: the new key is encoded, byte-identical keys are skipped, then
  `retain_versioned_keys()` + `Index::insert()` publish the new candidate before the
  row changes (insertion deduplicates `(key, rowid)` under the tree lock, so a retry
  cannot create duplicates). Old candidates stay for rollback and older ReadViews;
  readers compare a candidate's key against the selected row version, so a failed
  update leaves only harmless, filtered candidates. The `Index::insert()` result is
  checked — ART's legacy `nullptr` return is ambiguous between “rejected” and “key
  was new”.
- `parse_and_apply_delete()` → `Table::delete_row()`.

Each record is validated first (`validate_record()`): row-image propagation must carry
the real primary InnoDB creator id, and `commit_scn == 0` is a valid ACTIVE version.
An apply failure that cannot be undone sets `permanent_failure`, and the table is
quarantined rather than retried forever.

## 5.6 Legacy redo-log parser (reserved)

`populate/log_redolog.*` still contains a `LogParser` that walks `MLOG_REC_INSERT`,
`MLOG_REC_DELETE` and `MLOG_REC_UPDATE_IN_PLACE` records. It is **not** a wired
producer on this branch: `DIRECT_NOTIFICATION` (the notification path) is the active
default, and `REDO_LOG_PARSE` / `HYBRID` are documented as reserved. Treat that file
as reference material for a future redo-based producer, not as current behaviour.

# 6 Intelligent Optimization and Vectorized Execution

## 6.1 Pipeline overview

```
parse ─→ MySQL optimize ─→ PrepareSecondaryEngine ─→ SecondaryEnginePrePrepareHook
                                                          │ ML offload router
                                                          ▼
                    optimize_secondary_engine → RapidOptimize
                                                          │ Optimizer rules
                                                          │ plan → AccessPath
                                                          ▼
                              PathGenerator::CreateIteratorFromAccessPath
                                                          ▼
                        Vectorized* iterators (serial or morsel parallel)
```

## 6.2 Offload decision

The decision is spread over three hooks, in this order.

**1. `PrepareSecondaryEngine`** (per statement) — hard preconditions (§2.3), then the
resource admission and, in `COMMITTED_BINLOG` mode, the committed-binlog view pin:

```cpp
if (configured_change_propagation_mode.load() == CopyInfoMode::COMMITTED_BINLOG) {
  if (const char *error = CommittedBinlog::prepare_query(thd, lex, context->m_committed_binlog_scn)) {
    SetSecondaryEngineOffloadFailedReason(thd, error);
    return true;
  }
  context->m_committed_binlog_view = true;
}

if (const char *error = context->m_resource_scope.enter(thd, ResMgmt::WorkClass::AP, false)) {
  SetSecondaryEngineOffloadFailedReason(thd, error);
  my_error(ER_SECONDARY_ENGINE_PLUGIN, MYF(0), error);
  return true;
}
```

**2. `SecondaryEnginePrePrepareHook`** (before MySQL picks its plan) — decides whether
this query is a candidate at all. It picks one of three routers:

```cpp
if (!shannon_rpd_engine_cfg.dynamic_offloads || is_very_fast_query(thd))
  return ML::Query_arbitrator::standard_cost_threshold_classifier(thd);

// Populator idle → decision tree on static features; otherwise normalise the
// dynamic features (propagation lag, buffer pressure, ...) first.
bool use_decision_tree = !Populate::Populator::active() ||
                         (Populate::Populator::active() && Populate::pop_buff_empty());
return use_decision_tree
    ? ML::Query_arbitrator::decision_tree_classifier(thd)
    : ML::Query_arbitrator::dynamic_feature_normalization(thd);
```

The classifier models are runtime-replaceable artifacts; replacing one requires
matching the input feature schema and output layout, not a rebuild.

**3. `RapidOptimize`** (installed as the statement's secondary-engine optimizer) —
builds a Rapid plan and installs it only if the plan converts to a complete iterator
tree:

```cpp
static bool RapidOptimize(OptimizeContext *context, THD *thd, LEX *lex) {
  if (thd->variables.use_secondary_engine == SECONDARY_ENGINE_OFF)
    return reject("RapidOptimize, set use_secondary_engine to false");

  const auto pop_threshold = static_cast<ulonglong>(
      SHANNON_TO_MUCH_POP_THRESHOLD_RATIO * shannon_rpd_engine_cfg.pop_buff_sz_max);
  auto too_much_lagging = Populate::pop_buff_table_count() > SHANNON_POP_BUFF_THRESHOLD_COUNT ||
                          Populate::shannon_pop_data_sz > pop_threshold;
  if (unlikely(too_much_lagging)) return reject("RapidOptimize, the change propagation lag is too much");

  Query_expression *unit = lex->unit;
  if (unit == nullptr) return false;
  if (!unit->is_optimized() && unit->optimize(thd, nullptr, true, true)) return true;

  JOIN *join = unit->first_query_block() != nullptr ? unit->first_query_block()->join : nullptr;
  if (join == nullptr) return false;

  // Let the Rapid optimizer propose a plan; on any "cannot do it" outcome keep MySQL's.
  Optimizer rpd_optimizer;
  auto plan = rpd_optimizer.Optimize(context, thd, join);
  if (!plan) return false;

  AccessPath *candidate_root_path = plan->ToAccessPath(thd);
  if (thd->is_error()) return true;
  if (candidate_root_path == nullptr) return false;
  if (candidate_root_path == unit->root_access_path()) return false;

  auto candidate_root_iter = PathGenerator::CreateIteratorFromAccessPath(
      thd, context, candidate_root_path, join, /*eligible_for_batch_mode=*/true);
  if (!candidate_root_iter) {
    if (thd->is_error()) return true;
    return false;                       // keep the original plan
  }

  auto old_root_iter = unit->release_root_iterator();
  unit->root_access_path() = candidate_root_path;
  unit->set_root_iterator(candidate_root_iter);
  return false;
}
```

Everything is fail-closed: an unconvertible path, a declined plan or a failed
iterator construction means MySQL's original plan stays in place.

`CompareJoinCost()` / `RapidEstimateJoinCostHGO()` run the Rapid cost model
(`CostModelServer::Instance(Type::RPD_ENG)`) during join enumeration; in hypergraph
mode the cost already computed by `ModifyAccessPathCost` is reused.

## 6.3 Rules and costing

`Optimizer::AddDefaultRules()` registers rules in a deliberate order:

```cpp
m_optimize_rules.emplace_back(std::make_unique<PredicatePushDown>());   // predicates first
m_optimize_rules.emplace_back(std::make_unique<StorageIndexPrune>());   // then IMCU pruning
m_optimize_rules.emplace_back(std::make_unique<ProjectionPruning>());   // then the column set
m_optimize_rules.emplace_back(std::make_unique<TopNPushDown>());        // LIMIT/OFFSET into scan
m_optimize_rules.emplace_back(std::make_unique<AggregationPushDown>()); // LocalAgg below HashJoin
m_optimize_rules.emplace_back(std::make_unique<CostRefinement>());      // re-estimate final plan
```

- `JoinReOrder` is **experimental and not registered**: its reconstruction does not
  yet preserve wrapper operators, original `AccessPath` metadata, join types and
  `STRAIGHT_JOIN` constraints.
- Rules are applied in order and traced under `opt_trace` as
  `rapid_optimizer_rules`; any rule that declines returns “keep the plan”.
- `TopNPushDown` is conservative: sorts, joins and aggregates are barriers, and a
  plain `LIMIT/OFFSET` is pushed only after predicates removed the filter.
- `AggregationPushDown` relocates a `LocalAgg` below its `HashJoin` child only where
  the join type and multiplicity prove it changes nothing.
- `CostRefinement` re-estimates the final Rapid plan after the structural rewrites;
  cardinality observations can be recorded post-optimization for tracing.

The cost model (`cost/`) prices scans, two-phase reads, joins, sorts, spills and
parallelism from IMCS statistics (row counts, NDV, histograms, zone maps), rather
than from InnoDB's index statistics.

## 6.4 Plan to iterators

The optimizer produces a `Plan` of `PlanNode`s (`ScanTable`, `Filter`, `HashJoin`,
`NestLoopJoin`, `LocalAgg`, `TopN`, `Sort`, `WindowFunc`, `Limit`, `Union`,
`MaterializeCTE`, `MaterializeDerived`, `Stream`, `RefLookup`, `ZeroRows`,
`MySQLNative`). `Plan::ToAccessPath()` converts that IR into MySQL `AccessPath`s
(using `RapidAccessPath` for Rapid-specific ones), and
`PathGenerator::CreateIteratorFromAccessPath()` builds the iterator tree:

| AccessPath | Iterator |
| --- | --- |
| `TABLE_SCAN` (Rapid) | `VectorizedTableScanIterator` (+ `VectorizedFilterIterator` when a predicate is pushed) |
| `INDEX_SCAN` | `VectorizedTableScanIterator` in ordered-index mode |
| `INDEX_LOOKUP` | `VectorizedLookup` |
| `HASH_JOIN` | `VectorizedHashJoinIterator` |
| `NESTED_LOOP_JOIN` | `VectorizedNestedLoopIterator` / `BatchNestedLoop` |
| `FILTER` | `VectorizedFilterIterator` |
| `SORT` | `VectorizedSortIterator` |
| `AGGREGATE` | `VectorizedAggregateIterator` |
| `TEMPTABLE_AGGREGATE` | `VectorizedTemptableAggregateIterator` |
| `WINDOW` | `VectorizedWindowIterator` |
| `LIMIT_OFFSET` | `VectorizedLimitIterator` |
| `STREAM` | `VectorizedStreamIterator` |
| `MATERIALIZE_*` | `VectorizedMaterializeIterator` |
| SQL row boundary | `VectorizedRecordIterator` |

If a scan will not be vectorized, the candidate path is rejected as a whole: handing a
predicate to the handler that the handler will not evaluate would silently return
unfiltered rows.

## 6.5 Batch contract

`BatchReadable` is the producer interface. It deliberately distinguishes two
deliveries:

```cpp
class BatchReadable {
 public:
  virtual bool SupportsBatchRead() const { return true; }
  virtual bool SupportsPackedReduction() const { return false; }

  // Dense batch: row i is at position i in every chunk.
  virtual int ReadBatch(std::pmr::vector<ColumnChunk> &chunks, size_t capacity,
                        size_t &rows_read) = 0;

  // Sparse selection: `selection` indexes physical rows in the caller-owned chunks.
  // An empty selection means the first rows_read rows are dense.
  virtual int ReadSelectedBatch(std::pmr::vector<ColumnChunk> &chunks, size_t capacity,
                                size_t &rows_read, std::pmr::vector<uint32_t> &selection) {
    selection.clear();
    return ReadBatch(chunks, capacity, rows_read);
  }

  virtual bool PushbackBatchTail(const std::pmr::vector<ColumnChunk> &chunks,
                                 size_t from_row, size_t total_rows) = 0;
};
```

- **Selection is the default** for filters, hash-join build/probe, sort, stream,
  materialize, nested loop and HASH aggregation without expression slots. It avoids
  copying every column of rows a filter already rejected.
- **Dense input** is required only where an operator works on contiguous batch
  positions: `VectorizedLimitIterator` (prefix counting), `VectorizedRecordIterator`
  (SQL row boundary), streaming/global aggregation and hash aggregation with synthetic
  expression slots, and parallel inner-block ingestion.
- Sparse chunks keep the full row extent; a rejected position holds a NULL
  placeholder, so consumers must obey the selection and must not infer row counts from
  chunk size.
- `VectorizedFilterIterator::ReadBatch()` is the explicit gather boundary;
  `ReadSelectedBatch()` does not compact chunks.
- `PushbackBatchTail()` exists because a GROUP BY boundary can fall inside a batch;
  rows after it must be re-delivered to the next group. Failure to buffer is an error,
  never a silently truncated result.

`ColumnChunk` is single-consumer by design (no per-value atomics on the append path).
It carries the data buffer, a NULL bitmap, `set_reduce_mask()` for bit-packed
reductions, and helpers such as `gather_in_place()`, `append_range_from()` and
`count_non_null()`.

## 6.6 Encoded predicates and deferred projection

- **Dictionary masks.** `Simple_Predicate::dictionary_mask()` evaluates supported
  string comparisons and LIKE once per dictionary entry and then filters on ids.
  Admission keeps the optimizer's safety whitelist (string equality/inequality and
  LIKE); string range pushdown stays disabled until PAD SPACE semantics are proven.
  NULL rows are evaluated outside the mask, and an id outside the captured dictionary
  falls back to scalar evaluation, so concurrent dictionary growth cannot drop rows.
- **Order ranks.** MIN/MAX over dictionary-backed string columns reduces by immutable
  collation ranks (`Dictionary::order_ranks()`), restoring one winner per batch. CHAR
  padding is removed with the charset's `lengthsp`; publication and snapshot restore
  invalidate cached ranks and masks.
- **LIKE.** Compilation shares the optimizer's charset/escape eligibility checks;
  LIKE takes precedence over other maskable AND terms in a filter. `OR` is never
  split.
- **Deferred projection.** A filter over a table scan requests only its condition
  columns, retains physical row ids, and calls `complete_projection()` for the
  remaining columns once the selection is final (§3.9). Every selected row must be
  recovered; a missing or misaligned row aborts the query.
- **Two-phase costing.** The optimizer prices the extra gather rather than assuming it
  is free, and pruning (storage-index zone maps) now also applies across joins.

These are instrumentation counters in `RapidMonitor::Metrics` (Debug builds log
them per statement as `RAPID_STATS [tag] field=delta ...`; the telemetry service
exports them as metrics). They are not entries in `SHOW GLOBAL STATUS`.

| Counter | Meaning |
| --- | --- |
| `query_dictionary_predicate_rows_total` | non-NULL rows filtered by comparison mask |
| `query_like_mask_rows_total` / `query_like_scalar_rows_total` | LIKE rows by mask/scalar (evaluation events, not distinct rows) |
| `query_vectorized_like_rows_total` | rows presented to a compiled LIKE stage |
| `query_vectorized_dictionary_minmax_rows_total` | values reduced/compared by rank |
| `query_late_predicate_rows_total` | rows returned by the condition-column read |
| `query_late_projection_cells_total` | selected row × deferred column cells gathered |

## 6.7 Aggregation, sort, window and join

- **Hash aggregation** spills per partition; `Item_sum_avg` hands its sum and count to
  the aggregation so `AVG` hashes. Group keys that are dictionary ids compare by rank.
- **Nested-loop and hash joins** stay on the batch path. The hash join supports
  adaptive runtime Bloom filters (also pushed into batch scans), selective join before
  aggregation, bounded growth with rehash when the estimate was too low, and spilling
  through `ReadBatch`. Outer-join NULL complements are tracked explicitly
  (`BatchNullRow()` / `PreservesBatchNullRows()`), because a table-level NULL row
  cannot be inferred from nullable column values.
- **Sort** consumes a selection, copies selected rows into its own representation and
  spills under its grant; **window** consumes dense SQL rows through the record
  adapter, because frames own a dense row representation.
- **Limit/offset** is pushed into the scan when no barrier intervenes.

## 6.8 Morsel-driven parallel execution

```cpp
class ParallelQueue {
 public:
  static constexpr size_t kClaimRows = 4096;
  void Add(size_t partition, size_t rows);
  bool Claim(Task *task);
  size_t size() const;      // upper bound on claims
};
```

- Rows are **not** pre-split. The queue holds one range per partition and hands out
  fixed 4096-row slices from one atomic cursor, so an early worker takes the next
  slice instead of waiting for the slowest pre-split chunk. A claim never straddles a
  partition.
- Admission is based on **real claim counts** (`tasks() * kClaimRows`), not on the
  optimizer's row estimate, and the source is built before the expensive preparation
  (vectorization analysis, group-key ranks, expression programs) so a rejected
  pipeline does not pay for it.
- Workers use `os_thread_create` + `IB_thread`, independent internal `THD`s and
  private column/expression buffers. The thread instrument is
  `thread/rapid/parallel_worker` with a Rapid-owned PSI key.
- Workers only read the coordinator's cursor pins, predicates and ReadView. The
  coordinator must join all workers and destroy the source before advancing the
  cursor/transaction or releasing pins.
- Hash joins build private worker batches, combine partition metadata and finalize
  disjoint partitions in a second phase; only after both barriers succeed does the
  foreground publish the read-only table and materialize SQL results.
- Without a required output order, grouping uses the first serial input ordinal (in
  memory and when merging spill runs), including build-row fanout at joins. An
  explicit required order wins; SQL still needs `ORDER BY` for a guaranteed order.
- `rapid_parallel_workers` is a **session** maximum per pipeline (default 1, range
  1..1024, clamped to what the process's CPU affinity allows).
  `rapid_parallel_max_workers` is a **global, startup-only** process limit
  (`PLUGIN_VAR_READONLY`, 1..1024, default derived from the affinity mask); it is
  handed to `WorkGovernor::configure_parallel_limit()` at plugin init.
- `WorkGovernor` reserves all worker slots for one pipeline without waiting; if
  unavailable, that pipeline runs serially. Slots are released only after all native
  threads joined.
- `STRICT_CPU` and `AUTO` isolation keep the serial pipeline: native `SYSTEM`
  workers cannot join a `USER` AP resource group, and `AUTO` would register background
  workers on TP CPUs.
- Budget refusal of a worker workspace discards the attempt and retries serially;
  actual pool exhaustion, thread-creation and I/O failures are statement errors.
  Cancellation stops consumption and the coordinator reports `ER_QUERY_INTERRUPTED`
  after joining.

## 6.9 Memory governance and resource groups

`RpdEngineConfig` (`include/rapid_config.h`) drives the pools:

- `rapid_memory_size_max` (bytes, default 2G, max 64G) is the process pool; table
  sub-pools are carved from it and sized from the InnoDB table's data volume.
- Query/operator/checkpoint work memory is managed in `sys_pool`, with per-operator
  grants and arbitration between operators. Spill admission is automatic and bounded
  (`window_spill_size_total/max`, `sort_spill_size_max`,
  `materialize_spill_size_max`).
- `rapid_resource_isolation` (`OFF` / `OBSERVE` / `SOFT` / `STRICT_CPU` / `AUTO`),
  `rapid_resource_ap_limit`, `rapid_resource_sync_limit`,
  `rapid_resource_maint_limit` and the resource group names
  (`rapid_resource_{ap,sync,maint,tp,maint_user}_group`) isolate analytical work from
  propagation and maintenance.
- GC/compaction knobs: `rapid_gc_interval_scn`, `rapid_gc_interval_seconds`,
  `rapid_purge_batch_size`, `rapid_min_versions_for_purge`,
  `rapid_purge_efficiency_threshold`, `rapid_max_purger_timeout` (seconds),
  and compaction thresholds.

## 6.10 SIMD and DPU offload

- SIMD kernels (`utils/SIMD*.h`, `SIMD_Impl.h`) implement the hot predicates,
  filters and reductions behind an ISA trait layer, so the same call site works on
  x86 and ARM.
- `dpu/` is a **hardware-offload dispatch skeleton**. `DeviceDispatcher` is the single
  dispatch point: backends are tried in registration order and the first that
  `Supports()` the request wins; the host backend is always registered and never
  claims, so `UNCLAIMED` always means “run the existing host path”. The policy is off
  by default (`enabled=false`, `min_rows=4096`) and a build without accelerators
  behaves exactly as before.

# 7 performance_schema

Rapid exposes six read-only `performance_schema` tables. The table definitions live in
`storage/perfschema/table_rpd_*.{h,cc}` and are registered in `pfs_engine_table.cc`'s
`all_shares[]`; they are created at bootstrap.

```
mysql> SHOW TABLES IN performance_schema LIKE '%rpd%';
+--------------------------------------+
| Tables_in_performance_schema (%rpd%) |
+--------------------------------------+
| rpd_column_id                        |
| rpd_columns                          |
| rpd_mirror                           |
| rpd_preload_stats                    |
| rpd_table_id                         |
| rpd_tables                           |
+--------------------------------------+
```

| Table | Contents |
| --- | --- |
| `rpd_tables` | one row per table targeted for load, in every load state: SCNs, pool type, data placement, rows, load status/progress, size, query count, timestamps, recovery source, load type, partition/zone-map metadata |
| `rpd_table_id` | `(ID, TABLE_NAME)` mapping; populated only after a table is registered, so it is the recovery-complete gate |
| `rpd_columns` | per column: `TABLE_ID`, `COLUMN_ID`, `NDV`, `ENCODING`, `DATA_PLACEMENT_INDEX`, `DICT_SIZE_BYTES` |
| `rpd_column_id` | `(ID, TABLE_ID, COLUMN_NAME)` mapping |
| `rpd_preload_stats` | preload counters/timestamps for self-load |
| `rpd_mirror` | registry of InnoDB tables seen by the DB system, with MySQL/Rapid access counts, importance, last-query timestamps, recommend thread count and partition information |

`rpd_tables` defines the load-state vocabulary the handler and autopilot use:

```
LOAD_STATUS ENUM('NOLOAD_RPDGSTABSTATE','LOADING_RPDGSTABSTATE','AVAIL_RPDGSTABSTATE',
                 'UNLOADING_RPDGSTABSTATE','INRECOVERY_RPDGSTABSTATE',
                 'STALE_RPDGSTABSTATE','UNAVAIL_RPDGSTABSTATE',
                 'RECOVERYFAILED_RPDGSTABSTATE')
```

Adding a table is three edits: `table_<name>.{h,cc}`, its CMake entry, and the share
entry in `pfs_engine_table.cc`:

```cpp
static PFS_engine_table_share *all_shares[] = {
    ...
    &table_rpd_column_id::m_share,
    &table_rpd_columns::m_share,
    &table_rpd_mirror::m_share,
    &table_rpd_table_id::m_share,
    &table_rpd_tables::m_share,
    &table_rpd_preload_stats::m_share,
    ...
};
```

Implementation pattern (read-only table):

```cpp
int table_rpd_columns::read_row_values(TABLE *table, unsigned char *buf,
                                       Field **fields, bool read_all) {
  Field *f;
  buf[0] = 0;

  for (; (f = *fields); fields++) {
    if (read_all || bitmap_is_set(table->read_set, f->field_index())) {
      switch (f->field_index()) {
        case 0: /** TABLE_ID */
          set_field_ulonglong(f, m_row.table_id);
          break;
        case 1: /** COLUMN_ID */
          set_field_ulonglong(f, m_row.colum_id);
          break;
        case 2: /** NDV */
          set_field_ulonglong(f, m_row.ndv);
          break;
        case 3: /** ENCODING */
          set_field_char_utf8mb4(f, m_row.encoding, strlen(m_row.encoding));
          break;
        case 4: /** DATA_PLACEMENT_INDEX */
          // Documented as NULL when the column is not a data placement key.
          if (m_row.data_placement_index == 0)
            f->set_null();
          else
            set_field_ulonglong(f, m_row.data_placement_index);
          break;
        case 5: /** DICT_SIZE_BYTES */
          set_field_ulonglong(f, m_row.dict_size_bytes);
          break;
        default:
          assert(false);
      }
    }
  }
  return 0;
}
```

NDV and the dictionary size are read live from the IMCS rather than from the
load-time snapshot, because both keep moving as changes propagate.

# 8 JavaScript Stored Procedure

## 8.1 Overview

JavaScript for Shannonbase MySQL is a new feature available. It allows users to
write JavaScript stored functions (and procedures) in the server that are executed
via [JerryScript](https://github.com/jerryscript-project/jerryscript), a lightweight
JavaScript engine. The functions can manipulate existing MySQL data irrespective of
the underlying storage engine (InnoDB or Rapid).

Users can now re-organize applications and move data-intensive complex operations
closer to their data; this reduces cloud egress cost and the effort required to
maintain data pipelines.

## 8.2 Challenges

Even with rich transaction processing, analytics, and machine learning inside the
database, complex and rapidly evolving data-intensive applications still force the
user to move large amounts of data to the client side. Enabling a full language
runtime inside the database has practical challenges:

- **Limitation of SQL.** SQL stored programs are interpreted and do not take
  advantage of compiler optimizations; the SQL dialect lacks user-defined types,
  containers and functional constructs, which makes complex logic hard to express.
- **Ecosystem of development.** Allowing a procedural runtime is not sufficient; the
  challenge is to give developers the freedom to use the ecosystem that comes with
  the language runtime (package managers, debuggers, editors, test frameworks).
- **Data Access API.** Introducing a new data-access API creates a steep learning
  curve; reusing existing client-server connectors and ORMs does not directly map to
  server-centric data processing.
- **Security.** Adding an execution engine expands the attack surface and must
  prevent unnecessary access to compute and memory resources.

> All of the above comes from Oracle, rights to it.

## 8.3 Usage

The syntax is the same as for SQL stored routines: use `CREATE FUNCTION` /
`CREATE PROCEDURE` with `LANGUAGE JAVASCRIPT`.

```sql
CREATE FUNCTION js_pow(arg1 INT, arg2 INT)
  RETURNS INT LANGUAGE JAVASCRIPT
AS $$
  let x = Math.pow(arg1, arg2);
  return x;
$$;
```

```sql
mysql> SELECT js_pow(4,5);
+-------------+
| js_pow(4,5) |
+-------------+
|        1024 |
+-------------+
```

`SHOW CREATE FUNCTION js_pow` echoes the body, the language and the routing
characteristics, just like for a SQL routine.

## 8.4 Executing SQL and sending result sets

A JavaScript routine can run SQL inside the server. The engine injects three native
functions into the JS global object when the routine starts
(`sp_extra_compiler_java::register_native_functions()`):

| JS function | Purpose |
| --- | --- |
| `exec_sql(sql)` | Execute one SQL statement; returns rows/values to JS |
| `send_result_set(rows)` | Stream a result set to the client |
| `result_set_close()` | Finish the current result-set cursor |

```js
CREATE PROCEDURE js_report(IN min_qty INT)
LANGUAGE JAVASCRIPT
AS $$
  const rows = exec_sql(`SELECT id, qty FROM shop.orders WHERE qty >= ${min_qty}`);
  send_result_set(rows);
$$;
```

Native helpers (`native_exec_sql`, `native_send_result_set`,
`native_result_set_close`, `native_fetch_all`, `native_engine_heap_bytes`) are
registered as JerryScript external functions and validated at the C++ boundary; a
non-string argument fails the call instead of being coerced.

## 8.5 Binlog

`CREATE FUNCTION` is DDL. With the binlog enabled the statement is recorded and
replayed on a replica — including the whole JavaScript body:

```
Event_type: Query
     Info: use `test`; CREATE DEFINER=`root`@`localhost` FUNCTION `js_pow`(arg1 INT, arg2 INT) RETURNS int
           NO SQL
           LANGUAGE JAVASCRIPT
           AS $$
            let x = Math.pow(arg1, arg2);
            return x;
           $$ /* xid=15 */
```

## 8.6 Internal implementation

- `sql/lex.h` and `sql/sql_yacc.yy` add the `JAVASCRIPT_SYM` keyword and accept
  `LANGUAGE_SYM JAVASCRIPT_SYM` in the routine characteristics.
- In `db_load_routine()` (`sql/sp.cc`) the routine definition is built according to
  the language. For a non-SQL routine the body is deliberately excluded from the
  compiled definition, because it is compiled by the extra compiler, not by the SQL
  parser:

```cpp
switch (is_language_of(sp_chistics->language.str)) {
  case enum_sp_language::SQL: {
    if (!create_string(thd, &defstr, ...body, sp_chistics, ...)) { ... }
  } break;
  case enum_sp_language::JAVASCRIPT: {
    /** Only a declaration is needed; the body is compiled separately. */
    if (!create_string(thd, &declare_str, ... /* with_body= */ false)) { ... }
  } break;
}
```

- Compilation stores the JavaScript body back on the routine:

```cpp
case enum_sp_language::JAVASCRIPT: {
  *sphp = sp_compile(thd, &declare_str, sql_mode, creation_ctx);
  (*sphp)->code     = {body, strlen(body)};
  (*sphp)->m_body_utf8 = {body, strlen(body)};
  (*sphp)->m_body   = {body, strlen(body)};
} break;
```

- At execution time, SQL routines use `execute()`; non-SQL routines use
  `sp_head::execute_compiled_sp()`. It binds the routine parameters as properties
  of the current JerryScript realm, then evaluates the body as an IIFE, so the body
  reads its parameters like ordinary globals:

```cpp
for (uint i = 0; i < argcount; ++i) {
  sp_variable *var = m_root_parsing_ctx->find_variable(i);
  if (!var) continue;
  jerry_value_t jval = item_to_jerry_value(argp[i]);
  jerry_value_t prop_name = jerry_string_sz(var->name.str);
  jerry_value_t set_res = jerry_object_set(global, prop_name, jval);
  ...
}

String wrapped("", m_creation_ctx->get_client_cs());
wrapped.append(STRING_WITH_LEN("(function() { "));
wrapped.append(body, body_len);
wrapped.append(STRING_WITH_LEN(" })()"));
result_v = jerry_eval(reinterpret_cast<const jerry_char_t *>(wrapped.ptr()),
                      wrapped.length(), JERRY_PARSE_NO_OPTS);
```

```cpp
class sp_extra_compiler {
 public:
  virtual bool compile(const char *code, size_t code_len) = 0;
  virtual bool execute() = 0;
  virtual void result() = 0;
  sp_compiler_type m_type;      // LANG_NONE/JAVASCRIPT/PYTHON/R/RUBY
  Field *m_return_fld;
};

class sp_extra_compiler_java : public sp_extra_compiler {
 public:
  bool compile(const char *code, size_t code_len) override;
  bool execute() override;
  void result() override;
  void set_thd(THD *thd);
  void register_native_functions();
 private:
  static jerry_value_t native_exec_sql(...);
  static jerry_value_t native_send_result_set(...);
  static jerry_value_t native_result_set_close(...);
  static jerry_value_t execute_sql_internal(THD *thd, const std::string &sql);
  jerry_value_t m_parsed_code, m_ret_val;
  THD *m_thd;
};
```

- JerryScript is built with `JERRY_EXTERNAL_CONTEXT`; the engine provides the
  per-thread arena through `jerry_port_context_alloc()` and reserves
  `SHANNONBASE_JERRY_HEAP_KB` up front (the same number the build passes to
  jerry-core as `JERRY_GLOBAL_HEAP_SIZE`). The arena is kept across
  `jerry_init()`/`jerry_cleanup()`, which run once per routine invocation.
- A typical call stack:

```
sp_rcontext::set_return_value
sp_instr_freturn::exec_core
sp_lex_instr::execute_expression
sp_head::execute
sp_head::execute_function
Item_func_sp::execute_impl
Item_func_sp::val_int
Query_expression::ExecuteIteratorQuery
mysql_execute_command
dispatch_sql_command
```

# 9 GenAI

## 9.1 Embedding

### 9.1.1 Embedding a row

`sys.ML_EMBED_ROW` encodes text into a `VECTOR`:

```sql
SELECT sys.ML_EMBED_ROW('What is artificial intelligence?',
                        JSON_OBJECT('model_id', 'all_minilm_l12_v2'))
  INTO @text_embedding;
```

Options: `model_id`, `truncate`. Supported models include `all-MiniLM-L12-v2`
(`all_minilm_l12_v2`) and `multilingual-e5-small`.

Implementation: the `sys` function is a thin SQL function over the native
`ML_MODEL_EMBED_ROW`:

```sql
CREATE DEFINER='mysql.sys'@'localhost' FUNCTION ml_embed_row (
    in_text TEXT, in_model_option JSON)
  RETURNS BLOB
  SQL SECURITY INVOKER
  DETERMINISTIC
  CONTAINS SQL
BEGIN
  DECLARE v_embed_row_res BLOB;
  SELECT ML_MODEL_EMBED_ROW(in_text, in_model_option) INTO v_embed_row_res;
  RETURN v_embed_row_res;
END$$
```

`Item_func_ml_embed_row::val_str()` calls
`ML::ML_embedding_row::GenerateEmbedding()` and serializes the float vector with
`Field_vector::precision`; an empty result raises `ER_ML_FAIL`, and an out-of-range
dimension raises `ER_TO_VECTOR_CONVERSION`.

### 9.1.2 Embedding a table

```sql
CALL sys.ML_EMBED_TABLE('demo_db.input.`Input`',
                        'demo_db.output.`Output`',
                        JSON_OBJECT('model_id', 'all_minilm_l12_v2',
                                    'batch_size', 500,
                                    'truncate', true));
```

Options: `model_id` (required), `truncate` (default true), `batch_size` (1..1000,
internal tables only), `details_column` (default `details`).

Validation performed by the procedure: exactly `DB.Table.Column` names, no backticks
or extra periods, input table must exist and have a primary key, input column must be
text/varchar/char, must not be part of the primary key and must not be NULL/empty; an
existing output table must be the input table, and the output column must not exist
yet. Output is produced by `sys.ML_EMBED_ROW` in batches, with an error-details column
for skipped rows.

## 9.2 Generation

`sys.ML_GENERATE` / `ML_MODEL_GENERATE` and `sys.ML_GENERATE_TABLE` /
`ML_MODEL_GENERATE_TABLE` run LLM inference. `ml/infra_component/` provides:

- `TextGenerator` (`llm_generate_onnx.*`) — local ONNX Runtime inference, with a KV
  cache manager, input-mode and layout detection, and CPU/GPU selection at load time;
- `OllamaGenerator` (`llm_generate_ollama.*`) — access to an Ollama service;
- `Tokenizer` (HuggingFace-compatible encodings), `llm_model_detector`
  (precision/device probes) and `PIIDetector` (entity types + masking policies, used
  to mask prompts/responses).

The llama.cpp backend is under evaluation (issue #714) and is not part of this
release; ONNX Runtime is required.

## 9.3 RAG

`sys.ML_RAG(query, out_output, options)` performs retrieval-augmented generation:

```sql
CALL sys.ML_RAG('How do I reset my password?', @answer,
  JSON_OBJECT('vector_store', JSON_ARRAY('demo_db.docs_vec'),
              'n_citations', 3,
              'distance_metric', 'COSINE',
              'embed_model_id', 'multilingual-e5-small'));
```

Options include `vector_store`, `schema`, `n_citations` (0..100), `distance_metric`
(`COSINE|DOT|EUCLIDEAN|L2|MANHATTAN|L1`), `document_name`, `skip_generate`,
`model_options`, `exclude_vector_store`, `exclude_document_name`,
`retrieval_options` and `vector_store_columns`. The result JSON contains `text` and
`citations` (segment, distance, document name, vector store). `sys.ML_RAG_TABLE`
does the same for a table of queries. Recall ranking goes beyond raw distance, and
`shannon_rag_context` covers the context-building path in the agent test suite.

## 9.4 NL2SQL

`sys.nl_sql(in_query_text, OUT out_output, in_options)` converts a natural-language
question into a `SELECT` and optionally executes it, returning metadata about the
generated statement. It uses `sys.ML_RETRIEVE_SCHEMA_METADATA` (schema, columns and
index information) as the grounding context.

## 9.5 Vector type and distance

The server has a native `VECTOR` type used by embedding columns. Vector scans are
supported with `COSINE`, `DOT`, `EUCLIDEAN`/`L2` and `MANHATTAN`/`L1` metrics; the
vector scan iterator is part of the batch executor.

# 10 Run MTRs

MySQL test cases are used to make sure your features do not break the correctness of
the others. The Rapid engine lives in the `secondary_engine` suite, ML in `ml`, the
agent runtime in `agent`.

```bash
cd mysql-test

# one suite, no warnings, keep going
./mtr --suite=secondary_engine --nowarnings --force --parallel=5

# a few tests
./mtr --suite=secondary_engine shannon_imcs_scan shannon_imcs_dml shannon_tpch

# with sanitizers
./mtr --suite=secondary_engine --sanitize

# ML and agent suites
./mtr --suite=ml --suite=agent --parallel=5

# reproduce a suspected flake (repeat instead of trusting one pass)
./mtr --suite=secondary_engine shannon_committed_binlog_coverage --repeat=6
```

Notes:

- `--nocheck-testcases` skips the “missing .result” check; do not use it to hide a
  missing golden file.
- Tests that need DBUG only (`SET debug=...`, `DEBUG_SYNC`, the `RAPID_STATS` line)
  are debug-only; knob- and renderer-based tests are expected to pass in **both**
  build types, because that surface is published in release too.
- Tests that touch ONNX models need the model files; in a local environment without
  them use `--mysqld=--loose-rapid_schema_embedding=OFF` (some suites ship a
  `-master.opt` doing exactly this).
- Gunits live under `unittest/gunit/secondary_engine/`: `bitpack-t`,
  `imcs_cu-t`, `imcs_imcu-t`, `imcs_table-t`, `imcs_column_statistics-t`,
  `publish_frontier-t`, `rapid_art-t`, `hash_join-t`, `rapid_aggregate_order-t`,
  `rapid_nested_loop-t`, `rapid_predicate_pushdown-t`, `rapid_storage_index-t`,
  `rapid_bloom_filter-t`, `rapid_columnar_join_work-t`, `rapid_fixed_key_sort-t`,
  `rapid_resources-t`, `rapid_ringbuffer-t`, `rapid_recovery_protocol-t`,
  `transaction_journal_purge-t`, `simd_kernels-t`, `autopilot_helpers-t`,
  `rapid_ml-t`.

# 11 Recovery and durability

Recovery is **per table** and has two lanes:

1. **Fast lane** — restore a native columnar checkpoint, then replay the committed
   MySQL binlog from the checkpoint's recorded boundary.
2. **Slow lane** — reload the table from InnoDB and start propagation.

Both lanes share one registration path: attach the change consumer, then publish the
loaded-table share. Only after that does `performance_schema.rpd_table_id` expose the
table, which is why that table is the “recovery complete” gate.

## 11.1 Checkpoints

- `rapid_reload_on_restart=ON` enables the background checkpoint scheduler
  (`Recovery::CheckpointScheduler`), which performs a periodic sweep of `READ_ONLY`
  IMCUs and on-demand checkpoints (enqueued after a primary reload).
- `TablePersistenceManager` (`imcs/table0persistence.*`) writes immutable generations:
  snapshots plus a manifest (`MANIFEST_MAGIC = 0x4E414D52`, v3), keeping
  `kMaxRetainedGenerations = 2`. Manifest v2 is still readable; unsupported formats
  force the source reload path.
- The manifest records table id, generation, schema fingerprint, snapshot/persisted
  SCNs, the committed binlog boundary (`BinlogPosition`) and, per IMCU, its state
  (`NEVER_CHECKPOINTED` / `CHECKPOINTED`), snapshot sequence, size, CRC and file.
- A checkpoint requires no pending notification and no uncommitted physical version.
  Creation captures the source boundary and mutation versions under the notification
  gate and all IMCU mutation locks, then releases them, streams each IMCU under that
  IMCU's mutation lock, and finally re-validates the boundary/versions; any change
  discards the generation. Durable publication happens after the locks are released.
- `CheckpointStore` abstracts publish/restore/invalidate/erase; the default
  `LocalCheckpointStore` uses the files written by `TablePersistenceManager`. Future
  object-store providers must publish their manifest last and stage complete
  generations locally.
- Deleted rows survive a checkpoint correctly: `Imcu::deserialize()` rebuilds
  `delete_count` from `del_mask->count_ones()` (the counter itself is not
  serialized), and restored CUs rebuild varlen references and dictionaries by id.

## 11.2 Startup

Startup follows HeatWave's asynchronous recovery boundary: Rapid init establishes
recovery ownership and starts the DD worker, which waits for MySQL
`SERVER_OPERATING`, discovers persisted `secondary_load` tables and dispatches
recovery jobs. MySQL can serve primary-engine requests while Rapid recovers. An AP
table is published only after its restore/reload and propagation registration succeed;
self-load waits until discovery and all recovery jobs finish.

`RecoveryManager::scan_pending_recovery()` runs synchronously before connections are
accepted and lists every table directory that holds checkpoints.
`note_unregistered_change()` is called by the source-DML hook for a table that is not
registered yet: if that table is pending, the on-disk image is durably revoked
(`reload_required` marker + taint tree) so the restart reloads from the primary. With
`rapid_reload_on_restart=OFF`, `revoke_all_on_disk()` revokes every image.

## 11.3 Failure handling

- A recovery job serializes through a per-table mutex and rechecks both “already
  loaded” and revocation after acquiring source MDL.
- Native replay always starts from a private restored image; a failed attempt discards
  it rather than appending another replay to partially recovered rows.
- A table with revoked eligibility or an inspection error stays unloaded until an
  explicit `ALTER TABLE ... SECONDARY_LOAD`.
- A propagation failure that cannot be undone quarantines the table
  (`RpdTable::quarantine_propagation()`), which blocks offload with a clear reason.
- `COMMITTED_BINLOG` quarantines a table with the same text regardless of which check
  noticed a bad configuration first, so the message is deterministic.

The safety boundary is explicit: Rapid keeps no source binlogs of its own, and a
**failed post-commit Rapid write never fails the source commit**. It may only prevent
an unsafe fast restore. The authoritative description is
`storage/rapid_engine/recovery/README.md`.

# 12 Observability and configuration

## 12.1 Status variables

`SHOW GLOBAL STATUS LIKE 'rapid%'` exposes runtime metrics only; configuration knobs
are `SHOW VARIABLES LIKE 'rapid%'` (they are never mirrored into the status
namespace, so a knob cannot shadow a metric).

The exported status metrics are a single X-macro list in `ha_shannon_rapid.cc`
(`RAPID_STATUS_VARS(X)`), so the struct field, the refresh and the `SHOW_VAR` entry
cannot drift apart. Each entry is exported as `rapid_<export_name>`:

| Name | Meaning |
| --- | --- |
| `rapid_mempool_capacity_bytes` | total size of the Rapid memory pool |
| `rapid_mempool_used_bytes` | bytes currently handed out |
| `rapid_mempool_failed_allocs` | allocations refused by the pool |
| `rapid_loaded_tables` | tables currently registered in IMCS |
| `rapid_total_rows` | rows resident in IMCS |
| `rapid_estimated_compressed_size_bytes` | estimated resident columnar size |
| `rapid_pop_tables_in_progress` | tables with propagation in flight |
| `rapid_pop_data_remaining_bytes` | bytes still queued in the propagation ring |
| `rapid_bg_queue_size` | background worker queue depth |
| `rapid_bg_tasks_failed` | failed background tasks |
| `rapid_query_rows_read_total` | rows read by Rapid scans |
| `rapid_query_offload_total` | statements executed by Rapid |
| `rapid_query_offload_fallback_total` | statements that fell back to InnoDB |

Plus two hand-written entries and five summary renderers (`SHOW_*_FUNC`, which read
live state on every call):

- `rapid_mempool_usage_percentage` (double; environment dependent — tests should
  assert presence/format, not a value) and `rapid_change_propagation_status`
  (`ON`/`OFF`).
- `rapid_sys_pool_status`, `rapid_parallel_worker_status`,
  `rapid_resource_status`, `rapid_resource_plan`, `rapid_resource_io_status`.

Deeper instrumentation (SIMD, dictionary masks, bit-packing, morsel workers, spills,
late projection, checkpoints) lives in `RapidMonitor::Metrics`
(`monitor/rapid_monitor.h`) and is exported through the telemetry metrics service
(`monitor/rapid_telemetry.*`, registered by `ensure_rapid_metrics()`), not through
`SHOW STATUS`. In debug builds the same counters are logged per statement:

```sql
SET SESSION debug = '+d,rapid_stats';   -- sampled in ha_rapid::reset()
-- error log: RAPID_STATS [tag] field=delta ...
```

## 12.2 `SHOW ENGINE INNODB STATUS`

`Rapid` is a sub-engine of InnoDB, but `PopulatorImpl::print_info_impl()` is
currently empty, so `SHOW ENGINE INNODB STATUS` does **not** include a Rapid
section. Use `performance_schema.rpd_*` (§7) plus the status variables above.

## 12.3 Configuration surface

Public system variables (all `rapid_*`):

| Group | Variables |
| --- | --- |
| Engine | `rapid_memory_size_max`, `rapid_reload_on_restart`, `rapid_schema_embedding`, `rapid_change_propagation_mode`, `rapid_use_dynamic_offload` |
| Loading | `rapid_parallel_load_max`, `rapid_parallel_load_threshold`, `rapid_parallel_part_load_threshold`, `rapid_async_column_threshold` |
| Execution | `rapid_parallel_workers`, `rapid_parallel_max_workers`, `rapid_query_sync_timeout_ms`, `rapid_window_spill_size_total`, `rapid_window_spill_size_max`, `rapid_sort_spill_size_max`, `rapid_materialize_spill_size_max` |
| Resources | `rapid_resource_isolation`, `rapid_resource_ap_limit`, `rapid_resource_sync_limit`, `rapid_resource_maint_limit`, `rapid_resource_ap_group`, `rapid_resource_sync_group`, `rapid_resource_maint_group`, `rapid_resource_tp_group`, `rapid_resource_maint_user_group` |
| Maintenance | `rapid_gc_interval_scn`, `rapid_gc_interval_seconds`, `rapid_purge_batch_size`, `rapid_min_versions_for_purge`, `rapid_purge_efficiency_threshold`, `rapid_max_purger_timeout` |
| Self-load | `rapid_self_load_enabled`, `rapid_self_load_interval_seconds`, `rapid_self_load_skip_quiet_check`, `rapid_self_load_base_relation_fill_percentage` |

Internal tuning knobs (`parallel_load_max`, `parallel_part_load_threshold`,
`async_column_threshold`, `self_load_*`, `max_purger_timeout`, `purge_batch_size`,
`min_versions_for_purge`, `purge_efficiency_threshold`, `gc_interval_scn`) are
`MYSQL_SYSVAR` entries, documented as internal but visible in `SHOW VARIABLES`.

# 13 Autopilot (self-load)

`storage/rapid_engine/autopilot/loader.*` implements the background load/unload
policy:

- `Registry` tracks every candidate InnoDB table with an estimated size and a
  stale/failure reason; it is also what feeds `performance_schema.rpd_mirror`.
- `SelfLoadManager` runs a worker that:
  - scores tables by importance (query count, execution time, decayed over time),
  - only loads when the system is quiet (unless `rapid_self_load_skip_quiet_check`),
  - respects a memory budget (`fits_memory_budget()`), filling the pool up to
    `rapid_self_load_base_relation_fill_percentage`,
  - unloads cold tables when space is needed,
  - reconciles broken propagation by reloading (or quarantining) affected tables.
- `rapid_self_load_interval_seconds` (default 86400) spaces the sweeps;
  `rpd_tables.LOAD_TYPE` reports `USER` vs `SELF` so operators can tell why a table
  is in memory.
- Self-load and recovery reload do not hold `MDL_EXCLUSIVE` the way a user
  `SECONDARY_LOAD` does; they coordinate through the load watermark and the
  propagation queue instead.
