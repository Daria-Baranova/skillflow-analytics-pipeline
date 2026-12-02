# soloskillflow — dbt project

The dbt part of the [SkillFlow pipeline](../README.md): it turns `raw` tables (loaded by dlt) into tested marts on PostgreSQL. Layers follow the dbt convention: staging → intermediate → marts.

| Folder | Schema | What is inside |
|---|---|---|
| `models/staging/` | `staging` | sources (tests + NBU freshness), 11 `stg_*` views, unit test for `parse_amount` |
| `seeds/` | `staging` | `country_aliases`, `channel_aliases`, `channels`, `plans` |
| `models/intermediate/` | `intermediate` | `int_user_first_steps` |
| `models/marts/core/` | `marts` | star schema: 6 dimensions + 6 facts (keys and measures only) |
| `models/marts/reporting/` | `marts` | 11 BI tables with enforced contracts, read by Superset; exposure `skillflow_product_metrics` |
| `macros/` | — | `parse_amount`, `alias_key`, `to_local_date` / `to_local_week`, `is_real_user`, `generate_schema_name` |
| `tests/` | — | singular tests: funnel, A/B sample ratio, acquisition reconciliation, mart completeness, refunds |
| `docs/data_quality.md` | — | profiling report: every issue found and how it is handled |

## Run
```bash
# profile: copy profiles.yml.example to ~/.dbt/profiles.yml and fill in the password
dbt deps                         # dbt_utils
dbt source freshness             # are NBU rates up to date?
dbt build                        # seeds, models, data tests and unit test in dependency order
dbt test --select test_type:unit # unit tests only
dbt docs generate && dbt docs serve
```

`dbt build` needs the role `superset_reader` in Postgres: all marts grant it `SELECT`, and the `on-run-end` hook grants `USAGE` on the `marts` schema. Superset sees nothing outside `marts`.

Project variables (`dbt_project.yml` → `vars`): reporting timezone, event-time tolerance, A/B z-values, calendar range and the main experiment id.
