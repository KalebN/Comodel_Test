# Order & Account Analytics — AtScale SML model

Semantic model for a direct-selling business operating in two markets (Japan, Korea) on BigQuery. It covers the order star (header, lines, adjustments, payments, shipments), a point-in-time (SCD2) account, market, a calendar + fiscal (Sep–Aug) date dimension, party attributes through a many-to-many bridge, and the Repeat Buyer and Renewal monthly snapshot metrics with last-year comparisons. Every join and business rule lives in the semantic layer (calculated columns and SQL query datasets) — no warehouse changes.

## Inputs

All inputs were supplied as one archive (`context/8cbf7b18-inputs.zip`); the archive and its extracted files are copied verbatim into `context/`.

| File | Description |
|---|---|
| `context/use_case.md` | Use case: business context, personas, authoritative business definitions (Repeat Buyer, Renewal, fiscal calendar, Order Type), modeling challenges, reference design (datasets, dimensions, relationships, metrics, MDX calcs) and Appendix A query-dataset SQL. |
| `context/nlqs.md` | 24 natural-language questions across Orders, Repeat buyers, Renewal and Party. |
| `context/ddl.sql` | BigQuery DDL for 13 tables across `order_mart`, `common_mart`, `dates_mart`, `account_mart`. |
| `context/erd.mmd` | Mermaid ERD of the source tables. |
| `context/data_profile.yaml` | Partial data profile (row counts, declared keys, value distributions, inferred relationships). |
| `context/build.yaml` | Build configuration (warehouse, connections, names, UDH, time window, exclusions). |
| Target warehouse | BigQuery, project `amw-semantic-layer-poc-dev` (from build.yaml). |
| Live database access | (not provided — data profile used instead) |
| Existing SML | (not provided) |

## Build parameters

| Parameter | Value | Source |
|---|---|---|
| `unrelated_dimension_handling` | `repeat` | build.yaml |
| `warehouse` | BigQuery (AtScale data source `as_connection` as named in build.yaml) | build.yaml |
| `database` | `amw-semantic-layer-poc-dev` | build.yaml |
| connections | `con_amw-semantic-layer-poc-dev_order_mart` (order_mart), `con_amw-semantic-layer-poc-dev_common_mart` (common_mart), `con_amw-semantic-layer-poc-dev_dates_mart` (dates_mart) | build.yaml |
| `model_unique_name` | `order_account_analytics` | build.yaml |
| `catalog_unique_name` | `order_account_analytics_catalog` | build.yaml |
| `currency` | local (JPY / KRW), no conversion | build.yaml |
| `time_window` | fiscal (Sep–Aug, named by end year) plus a calendar hierarchy | build.yaml |
| `use_cases_covered` | all | build.yaml |
| `use_cases_excluded` | operational reporting (spec pending) | build.yaml |
| `semi_additive_default` | `last_non_empty` for repeat-buyer and renewal snapshot measures; order facts are `sum` | build.yaml |
| `mode` / `on_uncertain` | programmatic / fail | build.yaml |
| SML catalog version | 1.7 | Rule 6 default |

## Assumptions and decisions

- **Reference design followed as authoritative** — use_case.md §5 and Appendix A specify object unique names, keys, hierarchies, relationships, metrics, MDX and query-dataset SQL; these were emitted as specified (the use case says to reuse the reference names).
- **Query-dataset SQL is verbatim from Appendix A**, with one change: a SQL comment in `qds_renewal_monthly` that named the company was genericized (Rule 18). Query logic is unchanged.
- **Company name kept only in physical identifiers** (Rule 18 exception / Rule 17): the connections' `as_connection` (the AtScale data source name), the BigQuery project id in `database:` and in the query-dataset SQL, the connection unique_names fixed in build.yaml, and three physical column names on `fct_order` / `dim_affiliate`. All logical names, labels and descriptions are generic.
- **Physical datasets carry every DDL column** (`fct_order`, `fct_order_lines`, `fct_adjustment`, `fct_payment`, `fct_shipment`, `dim_affiliate`); `dim_date` (query dataset, `SELECT *`) lists every DDL column of `dates_mart.dim_date`. Type map: STRING→string, INT64→long, DATE→date, DATETIME→datetime, BOOL→boolean, NUMERIC→double.
- **Calculated-column SQL written in lowercase BigQuery** (`safe_cast`, `format_date`, `lpad`, …) so identifiers satisfy the lowercase storage-case check (Rule 1); string literals are unchanged. Semantics are identical to use_case.md §5.2.
- **Parallel-period keys added to `dim_date`** (Rule 13): calculated columns `prior_year` (year − 1), `prior_mo_yr_key_no` (YYYYMM − 100), `prior_fiscal_year` (fiscal_year − 1); `parallel_periods` set on `quarter`, `month`, `fiscal_quarter` and `fiscal_month`, pointing at the same-arity prior-year key of each level.
- **`is_unique_key`** set only where uniqueness is established: `Order` (profile: order_key distinct = row_count; qds_order keeps one row per order), `Market` (dim_affiliate PK), `Date_Dim Level` (dim_date PK). Omitted on Account Version and Party because the `-1` Unknown row is UNION-ed onto source tables whose own key domain is not profiled (Rule 16: omit when unknown).
- **`folder` placed in the model `metrics:` block only** — `folder` is not a property of `metric` / `metric_calc` in the bundled SML spec.
- **Added calc `Repeat Buyers LY`** — NLQ 13 asks for repeat buyers vs the same month last year; built with the same fiscal-then-calendar ParallelPeriod pattern as the use case's LY rates.
- **Hierarchy and level labels** given business-friendly captions (e.g. `Date_Dim_Hierarchy` → "Calendar", `Fiscal_Hierarchy` → "Fiscal (Performance Year)", `Date_Dim Level` → "Date"); unique names (used in MDX) are unchanged.
- **Date conformance** (Rule 21): order facts reach `Date_Dim` through the Order dimension's embedded `Order_to_Date`; repeat-buyer and renewal query datasets join the same `Date_Dim` directly at `Date_Dim Level` (month_date = first of month). No role-playing.
- **`account_mart` tables have no standalone datasets** — they are read only inside query datasets (fully qualified), per use_case.md §5.1.
- **Out of scope** (use_case.md §7): currency conversion, product/item dimension, sponsor, bonus tables, payment/fulfilled role-played dates, PII party fields, and operational reporting.

## Generation summary

| Object | Count |
|---|---|
| Connections | 3 |
| Datasets | 13 (6 physical, 7 query datasets incl. `dim_date`) |
| Dimensions | 8 (6 standard/time, 2 degenerate) |
| Base metrics | 25 (6 semi-additive, last non-empty) |
| Calculated metrics | 10 |
| Model relationships | 11 |

- **Dimensions:** Order (embedded to Account, Market, Date), Account (SCD2; 4 hierarchies ending at hidden Account Version; embedded to the bridge), Market, Date_Dim (`type: time`; Calendar and Fiscal hierarchies sharing the Date leaf), Party (6 hierarchies ending at hidden Party), Account Party Bridge (hidden, `m2m: true` to Party), Payment Method and Adjustment Type (degenerate, listed in the model `dimensions:` block).
- **Role-play prefixes:** none.
- **Snowflake bridges:** none (embedded relationships only).
- **Calculated columns:** `fct_order.affiliate_id`, `fct_order.buyer_account_key`; `dim_date.quarter_name`, `month_label`, `fiscal_year_name`, `fiscal_month_label`, `fiscal_quarter_label`, `prior_year`, `prior_mo_yr_key_no`, `prior_fiscal_year`.
- **Semi-additive metrics:** Repeat Buyers, Buyers in Month, Active Buyers 3M (over `repeat_buyer_date`); ABOs Eligible for Renewal, ABOs Renewed, ABOs Still Active (over `renewal_date`).
- **NLQ coverage:** all 24 questions map to model metrics and attributes; NLQ 6 (share of subscription orders) is answered with Order Count by Order Type and the BI tool's percent-of-total.
- **Caveats:** do not filter on the semi-additive counts (filter on the rates or dates); use one calendar per query for LY/YoY calcs; open business questions in use_case.md §9 (which statuses count as a purchase, renewal contract types, time-zone basis) are carried as documented assumptions in the SQL.

## Reproducing this build

`context/` holds verbatim copies of every input — the original archive, the use case, NLQs, DDL, ERD, data profile and `build.yaml`. Re-running the generator with the same inputs and build parameters should produce an equivalent model.
