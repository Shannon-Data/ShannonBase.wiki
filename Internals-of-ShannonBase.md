# Overview
# Architecture
## Before the start
Shannonbase is an AI/ML empowered open source MySQL HTAP Database. which utilize AI/ML to enhance the AI/ML ability of Shannonbase.

With these employed features, shannonbase will has autonomous tuning, workloads predicting, auto index choice, index recommendation, selectivity estimation, etc. (ref: a phd dissertation from UC berkeley by [Zongheng Yang](https://www2.eecs.berkeley.edu/Pubs/TechRpts/2022/EECS-2022-194.pdf) and [MySQL heatwave](https://www.oracle.com/a/ocom/docs/mysql-database-service-with-heatwave.pdf).

In order to support analytical processing in mysql, shannonbase incorporate a secondary engine, which is an in-memory column engine to process analytical workloads. The secondary engine is new feature, which is introduced in MySQL 8.x, it provides an interface to support multi-model, heterogeneous database. It synchronize the data from primary engine(InnoDB) to secondary engine(Rapid).

Now, our in-memory column sotre, also called Rapid.

It will be based on MySQL 8.1. It aims to achieve at least x times higher query performance on TPC-H than that of xxx, with a more concise architecture and a query optimizer that can intelligently offload query workloads to corresponding storage engines.

The design philosophy of ShannonBase Rapid is modularity and performance-cost balance. The following outlines the new features that will be implemented in ShannonBase. To learn details about each feature, see the relevant chapter.

ShannonBase Rapid will still be an open source project, which is a counterpart of close source service, MySQL Heatwave.

At first, an in-memory column store (IMCS) will be used. Secondly, a cost-based query engine will be developed to automatically offload transactional and analytics workloads. Thirdly, ShannonBase Rapid will provide a vectorized execution engine and support massive parallel processing. In this way, the execution performance of ShannonBase Rapid will be at least xxx times as that of xxx.

ShannonBase will load the data into memory from InnoDB to Rapid, just the same as MySQL Heatwave does.

’‘’MySQL Analytics is an in-memory processing engine, data is only persisted in MySQL InnoDB storage engine.‘’‘

This sentence functions as the basic rule and guideline for us when implementation ShannonBase Rapid. This design document introduces the main changes that will be achieved and gives you an overview of architecture of ShannonBase.

The main design goals of ShannonBase will include:

- Large Scale.
- Real Time.
- Highly Fresh Data Changes.
- Strong Data Consistency.
- Query Performance Capability.
- Single System Interface.
- Workload Isolation.

## Overview of ShannonBase Rapid
ShannonBase is an integrated HTAP database that adopts hybrid row-column store and in-memory computing. It is fully compatible with MySQL version 8.1.

The architecture overview of ShannonBase
![image](https://github.com/Shannon-Data/ShannonBase/assets/143588379/8a3c05d0-6231-4c03-b5d5-2405a076e03d)

In MySQL 8.0, it provides the secondary engine which can intelligently route the TP workloads to the primary engine(InnonDB) and routes the AP workloads to secondary engine(Rapid), all these operations are based on the workload type.
![image](https://github.com/Shannon-Data/ShannonBase/assets/143588379/a4d8aa90-dbda-4180-bfb2-9129b68cbd96)

##  Query Engine
After all new SQL syntaxes are enabled, the server will understand all the SQL statements. When the server receives an SQL statement, the SQL string will create some SQL classes, such as PT_create_table_stmt after lexical processing and grammatical processing. We will not discuss how distributed query plans in MPP are generated in this document. Instead, we focus on ONE NODE and try to explain what happens in ONE node when processing an SQL statement.

In MySQL 8.0, when the cost of a query plan on the primary engine is greater than the threshold defined by the new system variable (secondary_engine_cost_threshold), the query optimization engine will offload this workload to the secondary engine, ensuring optimal processing efficiency.

At the last phase of query optimization, The query engine will add optimize_secondary_engine to determine to which engine will the workload route for execution by performing the following three steps:

Use the original processing way: unit->optimize().

Estimate the cost spent by each engine to process the query: current_query_cost and accumulate_current_query_cost.

If current_query_cost is greater than secondary_engine_cost_threshold, forward the workload to optimize_secondary_engine.
```
if (current_query_cost < variables.secondary_engine_cost_threshold) 
    return false; 
optimize_secondary_engine;
```
In future, after ShannonBase achieves MPP, the way that ShannonBase processes SQL statements will be different from centralized systems. A distributed query plan will be generated after query optimization is completed.

## Execution Engine
As for the execution engine, a vectorized execution engine will be incorporated in ShannonBase. Shannonbase will support parallel query and vectorized execution. A column-based AP system is native to implement a vectorized execution engine. The vectorized engine seems as a standard feature to improve the performance of AP workloads. RDBMS systems such as [ClickHouse](https://www.cockroachlabs.com/blog/how-we-built-a-vectorized-execution-engine/) also use vectorized execution engines.

Two ways are available to achieve vectorized execution as following:

Use SIMD (single instruction, multiple data) to re-write execution plans.
Multiple tuples will be fetched in an iteration, rather than a-tuple-an-iteration.
Use GCC to generate vectorized code.
Some aggregation functions such as count(), sum(), and avg() can be executed in parallel mode. After a query plan is dispatched on a data node through the management node, the execution engine executes this query plan in parallel and the job is divided into sub-jobs and simultaneously executed through threads. The framework of parallel execution is discussed in issue #xxxx. You can refere to MySQL NDB cluster.

MySQL Cluster has a unique parallel query engine. It gives a consistent consolidated transactional view of the entire distributed partitioned dataset. This makes designing and programming scaleable distributed applications straightforward and extremely simple. The developer can completely focus on the application logic and doesn’t need to think about data distribution.

## Rapid, A In-Memory Column Store Secondary Engine

# Internals
## 1 Getting TRX_ID from InnoDB

In Shannonbase, we have introduced a hidden column, db_trx_id, designed to store the trxid from InnoDB records. When executing the secondary_load command in Shannonbase, a full table scan is performed on the specified loaded table, and all visible records in the table are loaded into the Shannonbase Rapid engine. Therefore, the trxid for each record is similarly loaded into the Shannonbase Rapid engine in columnar format. 
The following picture illustrates the internal layout of a row in innodb engine.
![image](https://github.com/Shannon-Data/ShannonBase/assets/143588379/3838021d-ab77-4a8b-aa01-8b371d6d7c70)

When a row loaded into ShannonBase Rapid Engine, it's divided into parts, each field stored as an independent file. 
![image](https://github.com/Shannon-Data/ShannonBase/assets/143588379/8c11ada6-e327-4a8a-91a4-09684d262bde)

In order to identify the visibility of a columar, a `TRX_ID` was attached, which got from its row information. An invisible field, `Field_sys_trx_id`, employed into Shannonbase to store the `TRX_ID` when we do full table scan in `alter table xxx secondary_load` executing stage.

### 1.1 The ghost column, `Field_sys_trx_id`
```
/**
 Field_sys_trx_id represented as an system column DB_TRX_ID  used for getting
 trx_id value from innodb to SQL.
 * */
class Field_sys_trx_id : public Field_longlong {
 public:
  using Field_longlong::store;
  static const int PACK_LENGTH_TRX_ID = MAX_DB_TRX_ID_WIDTH;

  Field_sys_trx_id(uchar *ptr_arg, uint32 len_arg)
      : Field_longlong(ptr_arg, len_arg, nullptr, 0, 0, "DB_TRX_ID", 0, false)
  {
    stored_in_db = false;
    set_hidden(dd::Column::enum_hidden_type::HT_HIDDEN_SE);
    set_column_format(COLUMN_FORMAT_TYPE_DEFAULT);
    set_flag(NO_DEFAULT_VALUE_FLAG);
    stored_in_db = true;
  }
  Field_sys_trx_id(uint32 len_arg, bool is_nullable_arg,
                   const char *field_name_arg, bool unsigned_arg)
      : Field_longlong(nullptr, len_arg, is_nullable_arg ? &dummy_null_buffer : nullptr,
		      0, 0, field_name_arg, 0, unsigned_arg)
  {
    stored_in_db = false;
    set_hidden(dd::Column::enum_hidden_type::HT_HIDDEN_SE);
    set_column_format(COLUMN_FORMAT_TYPE_DEFAULT);
    set_flag(NO_DEFAULT_VALUE_FLAG);
    stored_in_db = true;
  }
  type_conversion_status store(longlong nr, bool unsigned_val) final;
  enum_field_types type() const final { return MYSQL_TYPE_DB_TRX_ID; }
  uint32 pack_length() const final { return PACK_LENGTH_TRX_ID; }
  void sql_type(String &str) const final;
  Field_sys_trx_id *clone(MEM_ROOT *mem_root) const final {
    assert(type() == MYSQL_TYPE_DB_TRX_ID);
    return new (mem_root) Field_sys_trx_id(*this);
  }
  longlong val_int() const final;
};

```
### 1.2 Adding and Filling the ghost column

In open table stage, MySQL will filling the `TABLE_SHARE` from `dd`. Therefore, in order to keep `TRX_ID`, we need add a ghost column, 'Field_sys_trx_id' to the end of all use defined field.  In `open_table_from_share`, we allocate an extra `Field` to keep `Field_sys_trx_id`.
```
int  open_table_from_share(THD *thd, TABLE_SHARE *share, const char *alias,
                          uint db_stat, uint prgflag, uint ha_open_flags,
                          TABLE *outparam, bool is_create_table,
                          const dd::Table *table_def_param) {
   ...
  //Here we need an extra space to store 'ghost' column from table_share.
  if (!(field_ptr = root->ArrayAlloc<Field *>(share->fields + 1 + 1)))
    goto err; /* purecov: inspected */
  ...
```

After that, MySQL will fill all the allocated `Fields` information by `fill_columns_from_dd`. When all user defined columns are filled, we will add and fill the ghost column.
```
  bool is_in_upgrade = dd::upgrade_57::in_progress();
  bool is_system_objs = is_system_object(share->db.str, share->table_name.str);
  /*we dont add the extra file for system table or in upgrading phase.*/
  if (!is_in_upgrade && !is_system_objs){
    Create_field db_trx_id_field;
    db_trx_id_field.sql_type = MYSQL_TYPE_DB_TRX_ID;
    db_trx_id_field.is_nullable = db_trx_id_field.is_zerofill = false;
    db_trx_id_field.is_unsigned = true;
    Field *sys_trx_id_field = make_field(db_trx_id_field, share, "MYSQL_TYPE_DB_TRX_ID",
                                                    MAX_DB_TRX_ID_WIDTH, rec_pos, null_pos, 0);
    sys_trx_id_field->set_field_index(field_nr);
    share->field[field_nr] = sys_trx_id_field;
    assert (sys_trx_id_field->pack_length_in_rec() == MAX_DB_TRX_ID_WIDTH);
    //rec_pos += share->field[field_nr]->pack_length_in_rec();
    field_nr++;
    assert(share->fields + 1 == field_nr);
  }
```

In `open_table_from_share`, also should add an extra space for that ghost column. And, the `field_ptr` also should be set at here.
```
int  open_table_from_share(THD *thd, TABLE_SHARE *share, const char *alias,
                          uint db_stat, uint prgflag, uint ha_open_flags,
                          TABLE *outparam, bool is_create_table,
                          const dd::Table *table_def_param) {
  ...
  //Here we need an extra space to store 'ghost' column from table_share.
  if (!(field_ptr = root->ArrayAlloc<Field *>(share->fields + 1 + 1)))
    goto err; /* purecov: inspected */
  ...
```
Another extra space need is row's `record[0]`, which used to store row data loaded from InnoDB. 
```
int  open_table_from_share(THD *thd, TABLE_SHARE *share, const char *alias,
                          uint db_stat, uint prgflag, uint ha_open_flags,
                          TABLE *outparam, bool is_create_table,
                          const dd::Table *table_def_param) {
  ...
  //in find_record_length(), MAX_DB_TRX_ID_WIDTH is already added.
  record = root->ArrayAlloc<uchar>(share->rec_buff_length * records +
                                   share->null_bytes);
  ...
```
```
static bool find_record_length(const dd::Table &table, size_t min_length,
                               TABLE_SHARE *share) {
  ...
    // Loop over columns, count nullable and bit fields and find record length.
  for (const dd::Column *col_obj : table.columns()) {
    // Skip hidden columns
    if (col_obj->is_se_hidden()) continue;

    // Check if the field may be NULL.
    if (col_obj->is_nullable()) share->null_fields++;

    // Check if this is a BIT field with leftover bits in the preamble, and
    // adjust record length accordingly.
    if (col_obj->type() == dd::enum_column_types::BIT) {
      bool treat_bit_as_char;
      if (col_obj->options().get("treat_bit_as_char", &treat_bit_as_char))
        return true;

      if (!treat_bit_as_char && (col_obj->char_length() & 7))
        leftover_bits += col_obj->char_length() & 7;
    }

    // Increment record length.
    share->reclength += column_pack_length(*col_obj);
    share->fields++;
  }

  // Find preamble length and add it to the total record length.
  share->null_bytes = (share->null_fields + leftover_bits + 7) / 8;
  share->last_null_bit_pos = (share->null_fields + leftover_bits) & 7;
  share->reclength += share->null_bytes;

  // Hack to avoid bugs with small static rows in MySQL.
  share->reclength = std::max<size_t>(min_length, share->reclength);
  //Here, due to we need an extra space to store ghost column, db_trx_id length
  //therefore, 'MAX_DB_TRX_ID_WIDTH' is added.
  
  share->reclength += calc_pack_length(MYSQL_TYPE_DB_TRX_ID, 0);
  share->stored_rec_length = share->reclength;
  ...
```

By now, all the tables should have an extra invisible column, `Field_sys_trx_id`.

### 1.3 Building the template for InnoDB
The template is used in fast retrieval of just those column values MySQL needs in its processing. It used by `m_prebuilt` when we start to scan data in
innodb.

```
void ha_innobase::build_template(bool whole_row) {
  ...
  /**there're two places using this template for accelerating, one: select, another place is for DML
  in 'row_mysql_convert_row_to_innobase', it uses for build up innobase row format by using template.
  This field is need in any queries, so that we dont use 'build_template_needs_field()' to check it.
  only one we should know that the difference between index (secondary index)and primary key(cluster
  index). append the ghost field template at the end.
  */
  Field* db_trx_id_field = table->field[n_fields];
  if (db_trx_id_field) {
    assert(db_trx_id_field->type() == MYSQL_TYPE_DB_TRX_ID);
    mysql_row_templ_t *templ [[maybe_unused]] = build_template_field(
      m_prebuilt, clust_index, index, table, db_trx_id_field, 1, 0);
  }
  ...
```

### 1.4 Filling `TRX_ID` in InnoDB
In InnoDB `row_sel_field_store_in_mysql_format` function, It transform a row in innodb format to mysql format. 
```
/** Convert a non-SQL-NULL field from Innobase format to MySQL format. */
static inline void row_sel_field_store_in_mysql_format(
    byte *dest, const mysql_row_templ_t *templ, const dict_index_t *idx,
    ulint field, const byte *src, ulint len, ulint sec) {
  row_sel_field_store_in_mysql_format_func(
      dest, templ, idx, field,  src, len , sec);
}
```

```
void row_sel_field_store_in_mysql_format_func(
    byte *dest, const mysql_row_templ_t *templ, const dict_index_t *index,
    ulint field_no,  const byte *data,
    ulint len , ulint sec_field) {
   ...
       case DATA_SYS_CHILD:
    case DATA_SYS:
      /* These column types should never be shipped to MySQL. But, in Shannon,
         we will retrieve trx id to MySQL. */
      switch (prtype & DATA_SYS_PRTYPE_MASK) {
         case DATA_TRX_ID:
             id = mach_read_from_6(data);
             memcpy(dest, &id, sizeof(ib_id_t));
             break;
         case DATA_ROW_ID:
         case DATA_ROLL_PTR:
           assert(0);
           break;
      }
      break;
   ...
```

### 1.5 SQL Layer

***THE GHOST COLUMN IS INVISIBLE TO USER, THEREFORE, IT DONT ENABLE IN SQL LAYER***

### 1.6 Miscelleous
It only USE in InnoDB, not in MyISAM.

# Run MTRs
MySQL test cases are used to make sure 
```
./mtr --suite=xxx--nowarnings --force --nocheck-testcases --retry=0 [--sanitize] --parallel=5
```
