==========================================================================================
 METADATA TABLES: TRANSCRIPT SUMMARY (DataBeli E2E Azure project, 49:26 → 54:35)
==========================================================================================

SUMMARY
-------
- The SQL DB (ctrl schema) holds 3 tables: table_config, watermark, audit_log.
- table_config is the MAIN DRIVING TABLE. It has 5 rows = 5 tables to ingest:
    * 3 tables from Neon Postgres  (hospitals, doctors, patients)
    * 2 tables from ADLS as CSV    (lab_results, insurance_providers)
- 3 load types are supported: FULL, MERGE, APPEND.
- Only patients (MERGE) and lab_results (APPEND) are incremental,
  so only those 2 need a watermark row (table_id 3 and 4).
- Watermark starts at a very old date, so the first run picks up ALL existing data.
- audit_log records every pipeline run (status, row count, start/end time).
- Next step in the video: connect ADF to this SQL DB → build a metadata-driven pipeline.

==========================================================================================
 TABLE 1: ctrl.table_config   (WHAT to load, FROM where, TO where, HOW)
==========================================================================================
COLUMN               WHAT IT DOES
-------------------  ---------------------------------------------------------------------
table_id             Auto-generated unique ID (1,2,3...). Links to watermark and audit_log.
source_system        Where the data comes from: 'neon_postgres' or 'adls_csv'.
                     ADF uses it to pick the right source (Postgres copy vs CSV copy).
source_schema_name   DB schema in the source. Postgres = 'public'; ADLS = NULL (no schema).
source_table_name    Source table name (hospitals, doctors, patients...). Kept for ADLS too,
                     but not used there.
source_file_format   File type. Postgres = NULL (it's a table); ADLS = 'csv'.
source_path          ADLS folder where the CSV files sit (e.g. lab_results/).
                     Postgres = NULL. Kept simple: folder name = table name.
bronze_table_name    Table name to create in the BRONZE layer (raw copy).
silver_table_name    Table name to create in the SILVER layer (cleaned).
gold_table_name      Table name in the GOLD layer. NULL for now; filled in later by
                     separate SILVER_TO_GOLD rows.
load_type            HOW to load:
                       FULL   → replace all data every run
                       MERGE  → read only new rows (by watermark), then upsert by merge_keys
                                (update if it exists, insert if it's new)
                       APPEND → read only new rows (by watermark), then just insert
                                (CSV data never gets updated, so no merge is needed)
watermark_column     The column that tells "this row is new" (e.g. reported_at for
                     lab_results). Used only for MERGE / APPEND.
merge_keys           Key column(s) used to match rows in a MERGE (e.g. patient_id).
                     Used only when load_type = MERGE.
stage                Which flow the row belongs to:
                       SOURCE_TO_SILVER → 1:1 table mapping, runs as one single flow
                       SILVER_TO_GOLD   → separate gold entries (added later)
is_active            1 = pipeline picks this table, 0 = skip it.
                     A simple on/off switch, with no code change needed.
created_timestamp    Audit only: when the row was created. Not used by the pipeline.
updated_timestamp    Audit only: when the row was last changed. Not used by the pipeline.


# ##### ctrl.table_config

table_id | source_system | source_schema_name | source_table_name   | source_file_format | source_path         | bronze_table_name   | silver_table_name   | gold_table_name        | load_type | watermark_column | merge_keys | stage            | is_active | created_timestamp | updated_timestamp
---------+---------------+--------------------+---------------------+--------------------+---------------------+---------------------+---------------------+------------------------+-----------+------------------+------------+------------------+-----------+-------------------+------------------
1        | neon_postgres | public             | hospitals           | NULL               | NULL                | hospitals           | hospitals           | NULL                   | FULL      | NULL             | NULL       | SOURCE_TO_SILVER | 1         | SYSUTCDATETIME()  | SYSUTCDATETIME()
2        | neon_postgres | public             | doctors             | NULL               | NULL                | doctors             | doctors             | NULL                   | FULL      | NULL             | NULL       | SOURCE_TO_SILVER | 1         | SYSUTCDATETIME()  | SYSUTCDATETIME()
3        | neon_postgres | public             | patients            | NULL               | NULL                | patients            | patients            | NULL                   | MERGE     | updated_at       | patient_id | SOURCE_TO_SILVER | 1         | SYSUTCDATETIME()  | SYSUTCDATETIME()
4        | adls_csv      | NULL               | lab_results         | csv                | lab_results         | lab_results         | lab_results         | NULL                   | APPEND    | reported_at      | NULL       | SOURCE_TO_SILVER | 1         | SYSUTCDATETIME()  | SYSUTCDATETIME()
5        | adls_csv      | NULL               | insurance_providers | csv                | insurance_providers | insurance_providers | insurance_providers | NULL                   | FULL      | NULL             | NULL       | SOURCE_TO_SILVER | 1         | SYSUTCDATETIME()  | SYSUTCDATETIME()
6        | silver        | NULL               | NULL                | NULL               | NULL                | NULL                | NULL                | patient_360            | FULL      | NULL             | NULL       | SILVER_TO_GOLD   | 1         | SYSUTCDATETIME()  | SYSUTCDATETIME()
7        | silver        | NULL               | NULL                | NULL               | NULL                | NULL                | NULL                | hospital_daily_summary | FULL      | NULL             | NULL       | SILVER_TO_GOLD   | 1         | SYSUTCDATETIME()  | SYSUTCDATETIME()
8        | silver        | NULL               | NULL                | NULL               | NULL                | NULL                | NULL                | lab_test_trends        | FULL      | NULL             | NULL       | SILVER_TO_GOLD   | 1         | SYSUTCDATETIME()  | SYSUTCDATETIME()

==========================================================================================
 TABLE 2: ctrl.watermark   (WHERE did the last load stop?)
==========================================================================================
COLUMN                   WHAT IT DOES
-----------------------  -----------------------------------------------------------------
table_id                 Same ID as table_config (1:1). Only 3 (patients) and 4 (lab_results).
watermark_value          The last value loaded (max date/time). The next run reads only
                         rows > this value. It starts very old (e.g. 1900-01-01), so the
                         first run loads everything.
last_updated_timestamp   Note of when the watermark was last moved forward.

FLOW:  read watermark → copy rows WHERE watermark_column > watermark_value
       → load done → update watermark_value = new MAX(watermark_column)

==========================================================================================
 TABLE 3: ctrl.audit_log   (WHAT happened in each run?)
==========================================================================================
COLUMN             WHAT IT DOES
-----------------  -----------------------------------------------------------------------
audit_id           Auto-generated ID for each log row.
adf_run_id         ADF pipeline run ID (@pipeline().RunId). Helps trace the run in Monitor.
table_id           Which table was processed (FK → table_config, 1:N = many runs/table).
stage              SOURCE_TO_SILVER or SILVER_TO_GOLD.
status             IN_PROGRESS / SUCCESS / FAILED.
records_written    Number of rows written to the target table.
start_time         When processing of that table started.
end_time           When it finished.
created_timestamp  When this log row was inserted.

==========================================================================================
 RELATIONSHIPS
==========================================================================================
watermark  (1) ─── (1)  table_config  (1) ─── (N)  audit_log
                          ▲
                          └── ADF: Lookup (WHERE is_active = 1 AND stage = ...)
                                   → ForEach row → Copy (FULL / MERGE / APPEND)
                                   → write audit_log → update watermark
==========================================================================================