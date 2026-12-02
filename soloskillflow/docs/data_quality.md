# Data Quality Report — SkillFlow

Profiling of the `raw` tables (loaded by dlt) and how each issue is handled in `staging` (dbt `stg_*` models) and later layers.
Principle: bad values are **flagged and monitored**, not silently dropped. Known issues have `warn`-level tests, so they stay visible on every `dbt build`.

## Ingestion safeguards (raw, dlt)
| Safeguard | How |
|---|---|
| Explicit column types | `raw_contract.py`: a type for every column. Columns with dirty values stay `text` and are parsed in staging |
| Schema contract | `columns: freeze`, `data_type: freeze`: a new column or a value of the wrong type stops the load before anything is written. Migration procedure is documented in `raw_contract.py` |
| Lineage | `_source_file`: full path of the bucket file each row came from |
| Idempotent loads | buckets: full refresh (`replace`); NBU rates: incremental `merge` on (currency, date) |
| Source tests | `not_null` on the key and `_source_file` of every bucket table; NBU: unique (currency, date), accepted currencies, `not_null` rate |
| Freshness | `dbt source freshness` on NBU rates: warn after 3 days, error after 7 |

## payments (GCS)
| Issue | Rows | Fix in `stg_payments` |
|---|---|---|
| Exact duplicate rows | 40 | `row_number()` by `payment_id` |
| `amount_raw` in mixed text formats: `$9.99`, `416,25 UAH`, `3 332,92 UAH`, `-9.25 EUR` | all | macro `parse_amount`: keeps digits and separators, removes thousands separators, the last separator is the decimal one. Developed test-first (see below) |
| New `status` values or spellings (today only `succeeded` / `refunded`) | 0 now (guard) | `lower(trim())`; `accepted_values` test (error); `fct_payments` keeps only `succeeded` / `refunded` |
| Refunds stored as negative amounts | 82 | kept, flagged by `is_refund`; singular test: refund = status `refunded` = negative amount |

**Test-first (TDD) for `parse_amount`.** A dbt unit test (`models/staging/unit_tests.yml`) covers all formats, including the thousands separator `'1,234.56'`. It was written before the fix and failed with `invalid input syntax for type numeric: "1.234.56"`. After the macro was fixed, the test passed, and results on all 3,529 real amounts did not change.

## users (S3)
| Issue | Rows | Fix in `stg_users` |
|---|---|---|
| Exact duplicate rows | 150 | `row_number()` by `user_id`, earliest signup kept |
| `signup_at` in 3 text formats, all UTC: `2026-06-06 14:28:39`, `2026-06-03T17:30:52Z`, `24/06/2026 10:55` | 36,982 / 1,553 / 1,615 | raw column is `text` (contract); parsed explicitly with `+00`, so the session timezone cannot shift it |
| `country` spellings: `UA`, `ukraine`, `Ukraine ` | ~4,000 | seed `country_aliases`; unknown spelling → `is_unknown_country` (warn test) |
| `traffic_source` spellings, spaces in `device` | ~3,000 | seed `channel_aliases` → `is_unknown_channel` (warn test); `trim()` |
| Test accounts | 59 | kept, flagged by `is_test_account`; excluded only in marts (macro `is_real_user`) |

## subscriptions (S3)
| Issue | Rows | Fix in `stg_subscriptions` |
|---|---|---|
| Exact duplicate rows | 50 | `row_number()` |
| `trial_status` has 11 spellings (`conv`, `canceled`, `CONVERTED`) | ~900 | normalised to `active / converted / cancelled` |
| `converted` status without `converted_at` | 17 | kept; monitored by a `warn` test |

## lessons (GCS)
| Issue | Rows | Fix in `stg_lessons` |
|---|---|---|
| `duration_min` as text, `20` or `20 min` | 28 | strip ` min`, cast to INT |
| `is_active` as `yes / true / TRUE / 1 / false` | all | converted to boolean |

## lesson_progress (GCS)
| Issue | Rows | Fix in `stg_lesson_progress` |
|---|---|---|
| `completion_pct` as text, some with `%` | 1,423 | strip `%`, cast to INT |
| `completion_pct` > 100 (max 120) | — | capped at 100 with `least()` |
| `completed_at` earlier than `started_at` | 109 | set to NULL |
| `lesson_id` not present in `lessons` | 100 | kept; monitored by a `warn` relationships test |

## events (S3)
| Issue | Rows | Fix in `stg_events` |
|---|---|---|
| Duplicate `event_id` | 3,119 | `row_number()`, prefer non-null `user_id`, then later `event_ts` |
| Duplicate copies with `event_ts` shifted −3h (timezone bug) | 121 | later copy kept (verified against signup time) |
| NULL `user_id` | 1,575 | recovered from `session_id` (`S<user_id>-<date>`) |
| `event_name`, `platform` in mixed case | ~45,000 | `lower(trim())` |
| Lesson completed before signup event: offsets are whole days (−1…−9 days), not a timezone shift | 66 users | flagged `has_invalid_ttfv`; `hours_to_first_value` = NULL; monitored by a `warn` test on raw timestamps |
| ~2% of single events of every type shifted by about −3h (same timezone bug as in duplicates); ~100 per step shifted by whole days | ~770 users per funnel step | strict funnel requires step order with a 3-hour tolerance (`event_time_tolerance_hours`) |
| Two signup times: users table vs signup event; the event is shifted by −3h for 742 users (event-time bug) | 232 users with different signup date | `dim_users.signup_at` (users table) is the single source of truth; the event is kept as `signup_event_at` for reference |

## experiments (S3)
| Issue | Rows | Fix in `stg_experiments` |
|---|---|---|
| Groups named `A / B / a / B ` and `control / treatment` | ~4,500 | `control → A`, `treatment → B`, `upper(trim())` |
| Duplicate user assignments | 140 | one row per user: `sdk` over `manual_backfill`, then the earliest `assigned_at`, `_dlt_id` as a tie-breaker (deterministic) |
| Users with conflicting groups (A and B) | 60 | flagged `has_conflicting_groups`; excluded from the A/B analysis |

## marketing_spend (S3)
| Issue | Rows | Fix in `stg_marketing_spend` |
|---|---|---|
| `spend_usd` as text in mixed formats | all | macro `parse_amount` (same as payments) |
| Negative spend | 2 | set to NULL, flagged by `is_negative_spend` |
| `channel` / `country` spellings: `paid_social`, `PaidSocial`, `GoogleAds` | ~400 | seeds `channel_aliases`, `country_aliases`; unknown → `is_unknown_*` (warn tests) |

## app_errors (GCS)
| Issue | Rows | Fix in `stg_app_errors` |
|---|---|---|
| `error_code` case and leading spaces | ~800 | `upper(trim())` |
| Errors from deleted users (`user_id` not in users) | 150 | kept; monitored by a `warn` relationships test |

## support_tickets (GCS)
| Issue | Rows | Fix in `stg_support_tickets` |
|---|---|---|
| `category` in mixed case | ~540 | `lower(trim())` |

## Known limitations
| Limitation | Impact |
|---|---|
| Activity data covers max 22 days after signup | D30 retention cannot be measured — D14 used instead |
| Events end on 2026-07-22 | July metrics (DAU/MAU) cover a partial month |
