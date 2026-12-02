# SkillFlow — Product Analytics Pipeline

[![CI](https://github.com/Daria-Baranova/skillflow-analytics-pipeline/actions/workflows/ci.yml/badge.svg)](https://github.com/Daria-Baranova/skillflow-analytics-pipeline/actions/workflows/ci.yml)

End-to-end analytics project for **SkillFlow**, a subscription e-learning app. **dlt** ingests raw data from **AWS S3**, **Google Cloud Storage** and the **National Bank of Ukraine API**. **dbt** models it on **PostgreSQL** following the dbt layer convention: raw → staging → intermediate → marts (star schema + BI tables). The data is tested, documented and shown in a self-explaining **Apache Superset** dashboard.

## Business questions
- Where do new users come from and what do they cost? (**Acquisition**)
- Do users reach value, and where do we lose them? (**Activation & Funnel**)
- Does the product become a habit? (**Engagement & Retention**)
- Do users pay, and does acquisition pay back? (**Revenue**)
- Should we roll out the new onboarding tested in an A/B experiment? (**Experiment**)

## Architecture

```mermaid
flowchart LR
    S3[(AWS S3<br/>users, events,<br/>subscriptions,<br/>experiments,<br/>marketing_spend)] --> DLT
    GCS[(Google Cloud Storage<br/>payments, lessons,<br/>lesson_progress,<br/>app_errors,<br/>support_tickets)] --> DLT
    NBU[(NBU API<br/>USD/EUR rates)] --> DLT
    DLT[dlt ingestion<br/>schema contract<br/>+ lineage column] --> RAW[raw<br/>11 source tables]
    RAW -->|dbt| STG[staging<br/>11 views + 4 seeds]
    STG -->|dbt| INT[intermediate<br/>first product steps]
    STG -->|dbt| CORE
    INT --> CORE
    subgraph MARTS[marts]
        CORE[core<br/>star schema<br/>6 dims + 6 facts] --> REP[reporting<br/>11 BI tables<br/>enforced contracts]
    end
    MARTS -->|read-only role,<br/>marts only| SS[Apache Superset<br/>7-tab dashboard]
    subgraph PostgreSQL
        RAW
        STG
        INT
        MARTS
    end
```

## Tech stack
| Layer | Tool |
|---|---|
| Ingestion | **dlt 1.30**: filesystem source for S3/GCS (streaming CSV/JSONL readers); NBU rates through dlt's `requests` helper (automatic retries), loaded incrementally with `merge` |
| Storage / warehouse | **PostgreSQL 18** |
| Transformation | **dbt-core 1.12** + dbt-postgres, **dbt_utils** |
| Data quality | **147 dbt data tests** (incl. source and 5 singular tests), **1 unit test**, source freshness, model contracts |
| CI | **GitHub Actions**: installs pinned dependencies, imports the Python modules, parses the dbt project |
| BI | **Apache Superset 6.1** in Docker, read-only DB role, dashboard exported as code |

## Data layers
| Layer | Schema | Built by | Contents |
|---|---|---|---|
| **Raw** | `raw` | dlt | 11 source tables, 1:1 with the files (CSV, JSONL) and the API. Explicit column types + schema contract; `_source_file` column = which file each row came from |
| **Staging** | `staging` | dbt (views) | 11 `stg_*` models + 4 seeds (alias dictionaries, channels, plans): deduplication, type casting, normalised categories, timezone fixes. Bad values are **flagged**, not silently dropped |
| **Intermediate** | `intermediate` | dbt (view) | `int_user_first_steps`: first time each user reached each product step |
| **Marts → core** | `marts` | dbt (tables) | Star schema. Dimensions: `dim_users`, `dim_date`, `dim_plans`, `dim_channels`, `dim_countries`, `dim_experiment_assignments`. Facts (keys + measures only): `fct_payments` (USD via daily NBU rates), `fct_subscriptions`, `fct_user_activity`, `fct_marketing_spend`, `fct_app_errors`, `fct_support_tickets` |
| **Marts → reporting** | `marts` | dbt (tables) | 11 wide `mart_*` tables for the dashboard (users, funnel, activity, retention, subscriptions, payments, MRR, acquisition, experiment), built from core. Enforced contracts; test accounts are excluded **only here**, by one macro (`is_real_user`) |

Layer names follow one convention, the dbt one (`staging → intermediate → marts`); dlt lands source data in `raw`. Superset reads only the `marts` schema.

## Data quality & engineering practices
Every source table was profiled before modelling. Highlights:
- **~3,500 duplicate rows** removed (payments, users, subscriptions, events, experiments).
- Amounts in **3 currencies and several text formats** (`$9.99`, `416,25 UAH`, `3 332,92 UAH`, `-9.25 EUR`) parsed by one macro and converted to USD with **daily NBU rates**.
- **Timezone bug:** `signup_at` comes in 3 text formats, all UTC, and is parsed explicitly. Duplicated events shifted by −3h: the correct copy is kept.
- 11 spellings of one subscription status, mixed-case categories and country/channel aliases are normalised through seed dictionaries.
- Impossible values (completion > 100%, completion before start, negative spend, lesson completed before signup) are fixed or set to NULL **and flagged**.
- Known orphans (deleted users, missing lessons) are kept and watched by `warn`-level tests.

How the pipeline protects itself:
- **Ingestion contract.** dlt has explicit column types and a schema contract (`columns: freeze`, `data_type: freeze`). A new column or a wrong type stops the load before anything is written. The contract has a documented migration procedure (`raw_contract.py`).
- **Lineage.** Every raw row has `_source_file`, the full path of the file it came from.
- **Source checks.** `not_null` tests on raw keys, unique (currency, date) for NBU rates, and `dbt source freshness`: warning after 3 days without new rates, error after 7.
- **Singular tests on business logic:** the funnel never grows, there is no sample ratio mismatch in the A/B test (χ²), the acquisition mart reconciles signups and spend with their sources, `mart_users` is complete, refunds are consistent.
- **Test-first (TDD).** The `parse_amount` macro was extended test-first. A dbt unit test for the thousands separator (`'1,234.56'`) was written first and failed (`invalid input syntax for type numeric`). Then the macro was fixed and the test passed.
- **Contracts on reporting marts.** Column names and types of every BI table are enforced, so the dashboard cannot break silently.
- **Reproducibility.** Pinned `requirements.txt`, `require-dbt-version`, example configs for secrets and the dbt profile, and CI on every push and pull request.

Full report: [`soloskillflow/docs/data_quality.md`](soloskillflow/docs/data_quality.md)

## Dashboard
7 tabs, each answering one business question. Every chart title is a question, and every tab has a "how to read" note. KPI colours compare each value with a target (🟢 target met, 🔴 not met). A **Glossary** tab defines every metric.

> **About targets.** Thresholds such as D1 retention ≥ 25%, activation ≥ 20%, stickiness ≥ 10% and refunds < 5% are working targets chosen for this case study, not sourced industry benchmarks. Published app benchmarks differ a lot by source, sample and retention definition.

| Overview | Funnel |
|---|---|
| ![Overview](docs/images/overview.png) | ![Funnel](docs/images/funnel.png) |
| **Retention** | **Experiment** |
| ![Retention](docs/images/retention.png) | ![Experiment](docs/images/experiment.png) |

## Key findings
Window: signups from Jun 1 to Jul 1 2026, **39,941 real users** (test accounts excluded).

1. **The paywall is the biggest leak.** Only **15.6%** of users who see the paywall start a trial, so **26k users** are lost at one step. The rate is similar in every channel (14.8–16.1%), so this is a product problem, not a traffic problem.
2. **The first experience does not hook users.** Activation (first completed lesson) is **14%**. D1 retention is **7.5%**: about 1 in 13 new users comes back the next day. The median time to the first completed lesson is **~4 days** (102 h).
3. **A small loyal core exists.** The retention curve flattens at **~3%** from day 2 to day 20: a shelf, not a drop to zero.
4. **Users who try, pay.** Trial → Paid is **52%** and the refund rate is **2.9%**, so monetisation works once users see value.
5. **Unit economics are negative.** ARPU is **$1.51** vs CAC per signup **$15.19** (paid channels $16–29). CAC per paying customer is **$299** vs MRR per subscription of about **$8.85**, so payback would take **~3 years** even with zero churn. Paid Social is the cheapest channel ($16 per signup); Email and Referral cost ~1.8× more ($28–29).
6. **A/B test: do not roll out as is.** The new onboarding lifts trial starts by **+6.9%** relative (11.93% → 12.76%, 95% CI +0.18…+1.47 pp). Activation, D1 return and payments show **no significant difference** (Bonferroni-corrected 99.17% CI). All **3 guardrails got worse**: app errors **+28.6%**, support tickets **+16.2%**, onboarding completion **−1.1%** (borderline). The groups are balanced (no SRM: 19,927 vs 19,954). Next step: fix the errors in the new flow and re-test.

## How to run
```bash
# 1. Python environment with pinned versions
python -m venv .venv
.venv\Scripts\activate            # Linux/macOS: source .venv/bin/activate
pip install -r requirements.txt

# 2. Configuration (real files with secrets are git-ignored)
#    .dlt/config.toml              → bucket addresses and NBU settings (no secrets)
#    .dlt/secrets.toml.example     → copy to .dlt/secrets.toml, fill Postgres, AWS and GCP keys
#    soloskillflow/profiles.yml.example → copy to ~/.dbt/profiles.yml, fill the Postgres password

# 3. Postgres: create the read-only role used by dbt grants and Superset
#    CREATE ROLE superset_reader LOGIN PASSWORD '<password>';

# 4. Ingest to raw (S3 + GCS full refresh, NBU rates incremental)
python ingest.py

# 5. Build, test and document all dbt layers
cd soloskillflow
dbt deps
dbt source freshness
dbt build
dbt docs generate && dbt docs serve

# 6. Dashboard: run Apache Superset 6.1 in Docker, connect Postgres as superset_reader,
#    then Dashboards → Import → superset/dashboard_export (zipped)
```

**Using your own buckets.** Put the files under `<base path>/table=<table>/dt=<YYYY-MM-DD>/<table>.<csv|jsonl>`, for example `s3://<bucket>/raw/source=skillflow/table=users/dt=2026-09-22/users.csv`. Set `<base path>` for S3 and GCS in `.dlt/config.toml`. Formats: `events` and `payments` are JSONL, all other tables are CSV.

## Project structure
```
├── ingest.py                    # dlt: S3 + GCS buckets and NBU rates → raw
├── raw_contract.py              # raw column types + schema contract
├── requirements.txt             # pinned Python dependencies
├── .dlt/                        # config.toml (no secrets) + secrets.toml.example
├── .github/workflows/ci.yml     # CI: install, import, dbt parse
├── soloskillflow/               # dbt project
│   ├── models/staging/          # sources (tests, freshness), stg_* models, unit test
│   ├── models/intermediate/     # int_user_first_steps
│   ├── models/marts/core/       # star schema: dims + facts
│   ├── models/marts/reporting/  # BI tables with contracts + exposure
│   ├── seeds/                   # alias dictionaries, channels, plans
│   ├── macros/                  # parse_amount, alias_key, local_time, is_real_user, schema names
│   ├── tests/                   # singular tests (funnel, SRM, reconciliation, refunds)
│   └── docs/data_quality.md     # profiling report
├── superset/dashboard_export/   # dashboard as code (YAML)
└── docs/images/                 # dashboard screenshots
```

## Limitations & next steps
- Data window: signups from Jun 1 to Jul 1 2026. Activity is tracked up to day 21 after signup, so D30 retention cannot be measured (D14 is used instead).
- Bucket tables are fully reloaded on each run (`replace`). This is idempotent and fine at this size. NBU rates are already incremental (`merge`). Next step: load buckets incrementally by `dt` partition and use incremental dbt models.
- CI checks that the code and the dbt project build; a full `dbt build` in CI would need a test database with sample data.
- No orchestration yet (Airflow / Dagster).

## Security
- Secrets live only in `.dlt/secrets.toml` and `~/.dbt/profiles.yml`, both outside Git. The repository has `*.example` templates only.
- Superset connects with the read-only `superset_reader` role. It has `SELECT` on the `marts` tables (dbt `grants`) and `USAGE` on the `marts` schema (dbt `on-run-end` hook), and no access to `raw`, `staging` or `intermediate`.
- Superset runs locally with default dev settings and is not intended for public exposure.
