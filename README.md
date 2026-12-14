# NIBM Data Engineering — Lab 03 starter (classroom revision)

Lecture 04: incremental ingestion and change capture. Follow the separate LMS PDF.
Previous Lab 02 dbt models are supplied complete. Use a fresh `nyc_taxi_lab03` database.

All data are bundled synthetic CSV fixtures in `data/samples/` (three months, a zone lookup,
and corrected January). No TLC download or archive backfill is needed. `setup` copies
missing files into the ignored `data/raw/` cache and loads reference zones. `stage-correction`
replaces only the working January file. `restore-samples` restores working files but does
not change the database; use a fresh dedicated database for a complete replay.

From the root, copy `.env.example` to `.env`, configure credentials, create the database,
run `uv sync --project etl`, `uv sync --project dbt`, then:

```
uv run --project etl python etl/cli.py setup
```

Implement four TODOs using the PDF: decision policy, atomic write, bounded range loop,
CDC applier. Run `uv run --project etl python -m unittest discover -s tests -p "test_*.py"`.
The untouched starter deliberately fails four policy tests and the new pipeline TODOs.
The final expected sample totals after correction are 6 trips and 103.00 in fares.

Clear inherited DB_HOST, DB_PORT, DB_NAME, DB_USER, DB_PASSWORD before dbt; run
`dbt debug` with the root `.env` and verify the connection fields before `dbt build`.
For CDC, run `sql/cdc_demo/setup.sql`, then `reset.sql` before seeding. Customer IDs
are immutable. The demo assumes sequential source transactions and one consumer.

Track bundled synthetic fixtures and code; never commit the working cache, credentials,
virtual environments, or LMS materials. Dependency installation may require internet;
the lab data path does not. The separate optional integration script needs a fresh
`nyc_taxi_lab03_test` database. No real TLC data or full historical archive is required.

## Lab 03 – Implementation Results

### Completed Tasks

- TODO 1: Checksum-based LOAD, SKIP and REPLACE policy.
- TODO 2: Atomic monthly replacement and metadata ledger updates.
- TODO 3: Bounded monthly range loading.
- TODO 4: Atomic CDC event application and checkpoint management.

### ETL Verification

- Initial loading and incremental loading completed successfully.
- Unchanged files were skipped without creating duplicate records.
- Simulated failure after DELETE preserved the previous successful ingestion state.
- Corrected January data was successfully loaded on retry.
- All three months were skipped during the final unchanged range execution.

### Final Dataset

| Month | Trips | Total Fare |
|---|---:|---:|
| January 2024 (Corrected) | 2 | 33.00 |
| February 2024 | 2 | 40.00 |
| March 2024 | 2 | 30.00 |
| **Total** | **6** | **103.00** |

### Test Results

- Python unit tests: 9 passed.
- dbt models: 5 built successfully.
- dbt data tests: 12 passed.
- dbt build summary: PASS=17, WARN=0, ERROR=0, SKIP=0.
- Raw data, fact table and daily report totals reconciled successfully.

### CDC Verification

- Timestamp watermark and tie-breaker exercises completed.
- Insert, update and delete events applied successfully.
- Transaction rollback, retry and replay verified.
- Final CDC checkpoint: 6.
- Source-to-target differences: 0 rows.
- Target-to-source differences: 0 rows.

Final target customer records:

| Customer ID | City |
|---:|---|
| 101 | Colombo |
| 102 | Matara |
| 104 | Negombo |

### Conclusion

The incremental loading and CDC pipeline was successfully implemented and verified using the provided synthetic sample datasets. All required implementation tasks and verification exercises were completed successfully.
