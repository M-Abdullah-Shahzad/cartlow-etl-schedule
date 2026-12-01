# Cartlow Incremental ETL Pipeline

![Python](https://img.shields.io/badge/Python-3.12-blue?logo=python) ![ETL](https://img.shields.io/badge/Pipeline-Incremental%20ETL-success) ![Databases](https://img.shields.io/badge/Databases-MariaDB%20%7C%20PostgreSQL-blue)

A Python pipeline that incrementally extracts Cartlow order records from **MariaDB**, transforms data in chunks, loads it into **PostgreSQL**, and can optionally request a Metabase schema refresh.

## Architecture

```mermaid
flowchart TD
 A[MariaDB source orders] --> B[Extract rows after last_id]
 B --> C[Chunk transformation]
 C --> D[PostgreSQL transaction]
 D --> E[Append order records]
 D --> F[Update pipeline high-water mark]
 E --> G[Target database]
 F --> G
 G --> H{Metabase configured?}
 H -->|Yes| I[Optional schema sync]
 H -->|No| J[Finish cycle]
 I --> J
```

## Requirements
- Python 3.12.
- MariaDB source access to `cartlow_prod.orders`.
- PostgreSQL target permissions for required schema and inserts.
- Optional Metabase instance and credentials.

## Setup

```bash
git clone https://github.com/M-Abdullah-Shahzad/cartlow-etl-schedule.git
cd cartlow-etl-schedule
python -m venv .venv
```

Activate:

```powershell
# Windows
.\.venv\Scripts\Activate.ps1
```

```bash
# macOS/Linux
source .venv/bin/activate
```

Install:

```bash
pip install -r requirements.txt
```

Copy `.env.example` to `.env` and configure `SOURCE_DATABASE_URL` and `TARGET_DATABASE_URL`. Optional Metabase variables are `METABASE_URL`, `METABASE_USERNAME`, `METABASE_PASSWORD` and `METABASE_DATABASE_ID`. Leave them unset to skip schema sync. Never commit populated credentials.

## Run once or schedule

One incremental cycle:

```bash
python schedule.py
```

For recurring runs, set a positive interval:

```env
ETL_INTERVAL_MINUTES=30
```

Then run `python schedule.py`. Set it to `0` for one-shot mode.

## Diagnostics and tests

Diagnostic:

```bash
python test.py
```

Development tests:

```bash
pip install -r requirements-dev.txt
python -m pytest -q
```

The documented unit tests use in-memory SQLite for transformation and transactional high-water-mark behaviour; they do not connect to production systems.

| Validation | Expected result |
|---|---|
| Missing source/target URL | Clear configuration failure |
| Empty source range | Cycle completes without duplicate inserts |
| Incremental extraction | Only IDs above saved high-water mark are selected |
| Transformation | Chunk is normalized consistently |
| Transaction | Target inserts and state update commit together |
| Failure during load | Transaction rolls back; state does not advance |
| Metabase unset | Optional sync is skipped |

## Operational notes
- Parameterized extraction uses the saved last ID.
- Chunking bounds memory use.
- Insert and high-water-mark update share a target transaction.
- Metabase sync is optional.
- The diagnostic is not a substitute for a production reconciliation and monitoring strategy.

## Security
Never commit database URLs, passwords, API tokens or exports. Rotate any credentials that have ever been committed; deleting a secret from the latest README does not remove it from Git history.

## License
See repository for licensing terms.
