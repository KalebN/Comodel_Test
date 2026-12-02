# Order & Account Analytics — Use Case

## 1. Business context

A direct-selling company runs orders through independent business owners (ABOs), members and customers in two markets, **Japan** (affiliate 70) and **Korea** (affiliate 180). Data lives in BigQuery project `amw-semantic-layer-poc-dev` in four datasets (schemas): `order_mart` (order facts), `account_mart` (accounts, parties, contracts), `common_mart` (affiliate/market) and `dates_mart` (generated date dimension).

The semantic model must:

1. Model the **order star** (order header, lines, adjustments, payments, shipments) and the **account star** (account, party) with no physical changes to the warehouse — every join and business rule is expressed in the semantic layer (calculated columns and SQL query datasets).
2. Define **Repeat Buyer** and **Renewal Rate** and make both available **by market, month and account type**.
3. Support BI (Tableau, Excel) and conversational analytics (AI assistant over the semantic layer) with clear names, folders and descriptions.

Amounts are in **local currency** (JPY, KRW). There is no exchange-rate table, so there is **no currency conversion**; do not add one. The display currency is the order's own currency.

## 2. Personas

- **Market / business performance analyst:** orders, value, PV/BV, buyers, repeat buyers by market, month and account type.
- **Membership / retention lead:** ABO renewal during the grace period, renewal rate vs last year, retention.
- **Operations analyst:** lines, quantities, payments, shipments and order-to-ship time by order type and channel.
- **Executive via conversational analytics:** plain-language questions answered from governed metrics.

## 3. Business definitions (authoritative)

### 3.1 Buyer and Repeat Buyer
- **Buyer in a month:** an account (market + account number) with at least one order whose `order_date` falls in that calendar month. Use `fct_order.ordering_account_id` with `affiliate_cd`.
- **Repeat Buyer:** an account that was a buyer in **2 or more of the last 3 months, including the reporting month** (reporting month + the 2 prior months).
- **Active Buyers (3-Month):** accounts that were buyers in **any** of those 3 months. **Repeat Buyer Rate** = Repeat Buyers / Active Buyers (3-Month).
- For the **first two months of each market's order data** the 3-month window is incomplete: Repeat Buyers and Active Buyers must be **blank (NULL), not 0**, so the rate is blank. Buyers in Month is still reported.
- Every order type and status currently counts as a purchase (open question for the business; see §9).
- Repeat-buyer counts are point-in-time **monthly snapshot** measures: at quarter/year level they show the **last month** of the period (semi-additive, last non-empty), never a sum of months.
- Account type for repeat buyers is the account version **in effect at that month end** (`account_mart.dim_account_monthly_snapshot`).

### 3.2 Renewal
- **Eligible for renewal:** an account that is an **active ABO** (`account_type_cd = 'I'` and `is_active`) at the **end of the performance (fiscal) year, which ends in August** (August month-end row of `dim_account_monthly_snapshot`). Japan and Korea only.
- **Grace period:** 3 months after the year end — **September, October, November**. The renewal measures exist only in those three months.
- **Renewed:** the eligible ABO has a contract in `fct_account_contract` with `contract_type_cd IN ('RENEWAL','AUTO_RENEWAL')`, whose `end_date` is after the August year end, and whose effective date (`signed_date`, falling back to `accepted_date`; 1900-01-01 means missing) is **on or before the end of the reporting month**. Renewed is cumulative through the grace period.
- **Renewal Rate** = ABOs Renewed / ABOs Eligible for Renewal. At fiscal-year or fiscal-Q1 level it shows the final (November) rate.
- **Contract history coverage:** renewal contracts do not exist for early cohorts (Korea before the Aug-2019 cohort, Japan before ~2022). When a market has **no renewal contracts at all for a cohort**, ABOs Renewed must be **NULL (blank), not 0**, so the rate is blank rather than a misleading 0%.
- **Still active (alternative signal):** the eligible ABO is still an active ABO in that month's snapshot. **ABO Retention Rate** = ABOs Still Active / ABOs Eligible for Renewal.
- Renewal measures are monthly snapshot measures (semi-additive, last non-empty over the month).
- A renewal cohort is labelled with the fiscal year of its grace months: the "FY 2026" Renewal Rate is the cohort that was active at the end of FY 2025 (Aug 2025).

### 3.3 Fiscal calendar
- Fiscal (performance) year runs **September to August** and is **named by the year it ends in** (FY 2026 = Sep 2025 – Aug 2026). `dim_date.fiscal_month` 1 = September; `fiscal_qtr` is a string '1'–'4' (Q1 = Sep–Nov).
- Labels: "FY 2026", "FY 2026 Q1", "FY 2026 M01 (Sep)". Calendar labels: "2025 Q3", "2025-09".
- Quarter and month levels must be keyed **uniquely across years** (year+quarter, year+fiscal_qtr, YYYYMM, fiscal_year+fiscal_month) — keying on 1–4 / 1–12 alone collides across years.

### 3.4 Order Type
Derived from the order's boolean type flags, in priority order (first TRUE wins):

```sql
CASE
  WHEN is_registration_order IS TRUE THEN 'REGISTRATION'
  WHEN is_withholding_tax_order IS TRUE THEN 'WHT_ORDER'
  WHEN is_renewal_order IS TRUE THEN 'RENEWAL_ORDER'
  WHEN is_downgrade_order IS TRUE THEN 'RENEWAL_ORDER'
  WHEN is_upgrade_order IS TRUE THEN 'RENEWAL_ORDER'
  WHEN is_replacement_order IS TRUE THEN 'REPLACEMENT_ORDER'
  WHEN is_repair_order IS TRUE THEN 'REPAIR_ORDER'
  WHEN is_normal_order IS TRUE THEN 'NORMAL_ORDER'
  WHEN is_donation_order IS TRUE THEN 'DONATION_ORDER'
  WHEN is_service_order IS TRUE THEN 'SERVICE_ORDER'
  WHEN is_impersonation_order IS TRUE THEN 'IMPERSONATION_ORDER'
  WHEN is_pre_order IS TRUE THEN 'PREORDER'
  WHEN is_subscription_order IS TRUE THEN 'SUBSCRIPTION_ORDER'
  WHEN is_back_order IS TRUE THEN 'BACK_ORDER'
  ELSE 'NORMAL_ORDER'
END
```

### 3.5 Missing-value labels
- **"Unmatched"** — the model could not link the record (the -1 Unknown member), e.g. an order whose account/time matches no account version, or an account with no party link.
- **"Not Recorded"** — the record exists but the source holds no value (`'UNK'`, blank or NULL in the source).
- Every dimension that facts reach through a lookup has a **-1 member** so totals by any attribute tie back to the market total.

## 4. Key modeling challenges and the required approach

1. **SCD Type 2 account (range join).** Orders must pick up the account version in effect at order time: `dim_account.affiliate_id = SAFE_CAST(fct_order.affiliate_cd AS INT64)` AND `dim_account.account_id = fct_order.ordering_account_id` AND `order_ts` within `[valid_from_ts, valid_to_ts)`. Model relationships only support equality joins, so resolve the range join in a **SQL query dataset** (`qds_order`) that outputs `account_key` (COALESCE -1), one row per order (QUALIFY ROW_NUMBER ... = 1; BigQuery needs `WHERE TRUE` before QUALIFY). `order_ts` and `valid_from_ts` are different types: CAST both sides to DATETIME. The Account dimension's join target is the hidden **Account Version** level (account_key).
2. **Fact-to-fact (order header to child facts).** Lines, adjustments, payments and shipments do not carry account/market/date resolution. Make the order header a dimension (**Order Dimension**, backed by `qds_order`) with **embedded** relationships to Account (Account Version), Market and Date. All five order facts join Order Dimension on `order_key`. This conforms Account, Market and Date across all order facts with the range join written once.
3. **Every hierarchy in a dimension must end at the key level the facts join** (e.g. Account Type > Account Version (hidden)); otherwise the BI tools drop the hierarchy.
4. **Repeat Buyer and Renewal are not simple aggregations** of an existing fact. Build them in query datasets at account x month grain with 0/1 (or NULL) flags (`qds_repeat_buyer_monthly`, `qds_renewal_monthly`), joined to Date (month_date = first of month), Market and Account Version, exposed as semi-additive `sum` measures (position last over the date relationship) and `Divide()` calcs.
5. **Joint accounts (party).** An account can have several parties (`bridge_account_party`). Model Party through a hidden **many-to-many bridge dimension** (`Account Party Bridge`, keyed on affiliate_id+account_id, `m2m: true` to Party). Party attributes must count a joint account under each holder while totals count it once. Only **non-identifying** party attributes: party type, gender, age band, marital status, nationality, address region/city. **No names, emails, phones, street address, postal code, lat/long, ethnicity.**
6. **Date range:** `dim_date` spans 1900–2101. Back Date_Dim with a query dataset limited to **2016-09-01 through the end of the current fiscal year** (31 Aug), so time-intelligence calcs don't return ~200 empty years.
7. **Time intelligence (same period last year)** must work on both calendar and fiscal hierarchies with one measure: try the fiscal ParallelPeriod first, fall back to the calendar one. Shift **numerator and denominator separately** and divide (shifting the `Divide()` calc itself failed in the AtScale query planner). Do not use `.Level.Ordinal` (not supported).
8. **unrelated_dimensions_handling = repeat** on every base metric.
9. **Folders for Tableau:** dimension folders "Attributes - <Area>", metric folders "Metrics - <Area>", date folder "Date Dimension" (Tableau sorts folders alphabetically and has no nesting).

## 5. Target model (reference design)

The model unique_name in the reference implementation is a working name; generate a generic name (see build.yaml). Object unique names below are the reference names and should be reused.

### 5.1 Connections
Three connections on AtScale data source `Amway_GBQ`, database `amw-semantic-layer-poc-dev`: schemas `order_mart` (`con_amw-semantic-layer-poc-dev_order_mart`), `common_mart` (`con_amw-semantic-layer-poc-dev_common_mart`), `dates_mart` (`con_amw-semantic-layer-poc-dev_dates_mart`). `account_mart` tables are only read inside query datasets with fully qualified names, using the order_mart connection.

### 5.2 Datasets
Physical: `fct_order`, `fct_order_lines`, `fct_adjustment`, `fct_payment`, `fct_shipment` (order_mart), `dim_affiliate` (common_mart). Query datasets (SQL in Appendix A): `qds_order`, `qds_account`, `qds_account_party`, `qds_party`, `qds_repeat_buyer_monthly`, `qds_renewal_monthly`, and `dim_date` (query dataset over dates_mart.dim_date with the date-range filter).

Calculated columns:

| Dataset | Column | Type | SQL |
|---|---|---|---|
| dim_date | quarter_name | string | `CONCAT(CAST(year AS STRING), ' Q', CAST(quarter AS STRING))` |
| dim_date | month_label | string | `FORMAT_DATE('%Y-%m', full_date)` |
| dim_date | fiscal_year_name | string | `CONCAT('FY ', CAST(fiscal_year AS STRING))` |
| dim_date | fiscal_month_label | string | `CONCAT('FY ', CAST(fiscal_year AS STRING), ' M', LPAD(CAST(fiscal_month AS STRING), 2, '0'), ' (', FORMAT_DATE('%b', full_date), ')')` |
| dim_date | fiscal_quarter_label | string | `CONCAT('FY ', CAST(fiscal_year AS STRING), ' Q', CAST(fiscal_qtr AS STRING))` |
| fct_order | affiliate_id | long | `SAFE_CAST(affiliate_cd AS INT64)` |
| fct_order | buyer_account_key | string | `CONCAT(affiliate_cd, '-', CAST(ordering_account_id AS STRING))` |

### 5.3 Dimensions and hierarchies

### Order Dimension  (label: Order; type: standard)

Order header. Every order fact joins here on order_key and reaches Account, Market and Date (order date) through it.

Hierarchies (folder shown in brackets; levels top to bottom):
- Order Hierarchy [Attributes - Order]: Order + secondary: Order Status [key order_status], Order Currency [key currency_cd], Sales Channel [key sales_channel_cd], Order Type [key order_type]

Level attributes:
- Order: dataset qds_order, key [order_key], name order_key

Embedded relationships:
- Order_to_Account: qds_order.account_key (level Order) -> Account Dimension / Account Version
- Order_to_Market: qds_order.affiliate_id (level Order) -> Market Dimension / Market
- Order_to_Date: qds_order.order_date (level Order) -> Date_Dim / Date_Dim Level

### Account Dimension  (label: Account; type: standard)

Account (SCD2). Facts join the version in effect at the event (order time or month end), so Account Type is point in time; Current Account Type is today's value.

Hierarchies (folder shown in brackets; levels top to bottom):
- Account Hierarchy [Attributes - Account]: Account + secondary: Current Account Type [key current_account_type_desc] > Account Version (hidden)
- Account Type Hierarchy [Attributes - Account]: Account Type > Account Version (hidden)
- Account Status Hierarchy [Attributes - Account]: Account Status > Account Version (hidden)
- Business Nature Hierarchy [Attributes - Account]: Business Nature > Account Version (hidden)

Level attributes:
- Account: dataset qds_account, key [affiliate_id, account_id], name account_label
- Account Version: dataset qds_account, key [account_key], name account_key, hidden
- Account Type: dataset qds_account, key [account_type_cd, account_type_desc], name account_type_desc
- Account Status: dataset qds_account, key [account_status_name], name account_status_name
- Business Nature: dataset qds_account, key [business_nature_name], name business_nature_name

Embedded relationships:
- Account_to_Party_Bridge: qds_account.affiliate_id+account_id (level Account Version) -> Account Party Bridge / Account Party Bridge Key

### Market Dimension  (label: Market; type: standard)

Market (affiliate). Orders cover Japan and Korea.

Hierarchies (folder shown in brackets; levels top to bottom):
- Market Hierarchy [Attributes - Market]: Market + secondary: Affiliate Full Name [key affiliate_full_name], Market Currency [key default_iso_currency_cd]

Level attributes:
- Market: dataset dim_affiliate, key [affiliate_id], name affiliate_name

### Date_Dim  (label: Date Dimension; type: time)

Calendar from dates_mart.dim_date: calendar Year > Quarter > Month > Date, and performance (fiscal, Sep-Aug) Year > Quarter > Month > Date.

Hierarchies (folder shown in brackets; levels top to bottom):
- Date_Dim_Hierarchy [Date Dimension]: year > quarter + secondary: quarter_of_year [key quarter] > month + secondary: month_of_year [key month] > Date_Dim Level
- Fiscal_Hierarchy [Date Dimension]: fiscal_year > fiscal_quarter + secondary: fiscal_quarter_of_year [key fiscal_qtr] > fiscal_month > Date_Dim Level

Level attributes:
- Date_Dim Level: dataset dim_date, key [full_date], name full_date, time_unit day
- month: dataset dim_date, key [mo_yr_key_no], name month_label, sort mo_yr_key_no, time_unit month
- quarter: dataset dim_date, key [year, quarter], name quarter_name, time_unit quarter
- year: dataset dim_date, key [year], name year, time_unit year
- fiscal_year: dataset dim_date, key [fiscal_year], name fiscal_year_name, sort fiscal_year, time_unit year
- fiscal_month: dataset dim_date, key [fiscal_year, fiscal_month], name fiscal_month_label, time_unit month
- fiscal_quarter: dataset dim_date, key [fiscal_year, fiscal_qtr], name fiscal_quarter_label, time_unit quarter

### Party Dimension  (label: Party; type: standard)

The people (or organizations) on an account, with current non-identifying attributes. Linked to Account through the Account-Party bridge, so a joint account counts under each of its holders.

Hierarchies (folder shown in brackets; levels top to bottom):
- Party Region Hierarchy [Attributes - Party]: Region > City > Party (hidden)
- Gender Hierarchy [Attributes - Party]: Gender > Party (hidden)
- Age Band Hierarchy [Attributes - Party]: Age Band > Party (hidden)
- Party Type Hierarchy [Attributes - Party]: Party Type > Party (hidden)
- Marital Status Hierarchy [Attributes - Party]: Marital Status > Party (hidden)
- Nationality Hierarchy [Attributes - Party]: Nationality > Party (hidden)

Level attributes:
- Party: dataset qds_party, key [party_id], name party_id, hidden
- Region: dataset qds_party, key [address_country, region], name region
- City: dataset qds_party, key [address_country, region, city], name city
- Gender: dataset qds_party, key [gender], name gender
- Age Band: dataset qds_party, key [age_band], name age_band, sort age_band_sort
- Party Type: dataset qds_party, key [party_type], name party_type
- Marital Status: dataset qds_party, key [marital_status], name marital_status
- Nationality: dataset qds_party, key [nationality], name nationality

### Account Party Bridge  (label: Account Party Bridge; type: standard)

Hidden many-to-many bridge from Account to Party. Modeling utility, not for reporting.

Hierarchies (folder shown in brackets; levels top to bottom):
- Account Party Bridge Hierarchy (hidden) [Attributes - Party]: Account Party Bridge Key (hidden)

Level attributes:
- Account Party Bridge Key: dataset qds_account_party, key [affiliate_id, account_id], name account_id, hidden

Embedded relationships:
- Bridge_to_Party: qds_account_party.party_id (level Account Party Bridge Key) -> Party Dimension / Party (m2m: true)

### Payment Method Dimension  (label: Payment Method; degenerate)

Payment method code. Slices payment metrics only.

Hierarchies (folder shown in brackets; levels top to bottom):
- Payment Method Dimension [Attributes - Payment]: Payment Method

Level attributes:
- Payment Method: dataset fct_payment, key [payment_method_cd], name payment_method_cd

### Adjustment Type Dimension  (label: Adjustment Type; degenerate)

Adjustment type. Slices adjustment metrics only.

Hierarchies (folder shown in brackets; levels top to bottom):
- Adjustment Type Dimension [Attributes - Adjustment]: Adjustment Type

Level attributes:
- Adjustment Type: dataset fct_adjustment, key [adjustment_type], name adjustment_type


### 5.4 Model relationships (fact to dimension)

| Relationship | From dataset.column | To dimension / level |
|---|---|---|
| fct_order_to_Order | fct_order.order_key | Order Dimension / Order |
| fct_order_lines_to_Order | fct_order_lines.order_key | Order Dimension / Order |
| fct_adjustment_to_Order | fct_adjustment.order_key | Order Dimension / Order |
| fct_payment_to_Order | fct_payment.order_key | Order Dimension / Order |
| fct_shipment_to_Order | fct_shipment.order_key | Order Dimension / Order |
| repeat_buyer_date | qds_repeat_buyer_monthly.month_date | Date_Dim / Date_Dim Level |
| repeat_buyer_market | qds_repeat_buyer_monthly.affiliate_id | Market Dimension / Market |
| repeat_buyer_account | qds_repeat_buyer_monthly.account_key | Account Dimension / Account Version |
| renewal_date | qds_renewal_monthly.month_date | Date_Dim / Date_Dim Level |
| renewal_market | qds_renewal_monthly.affiliate_id | Market Dimension / Market |
| renewal_account | qds_renewal_monthly.account_key | Account Dimension / Account Version |

Degenerate dimensions listed in the model `dimensions:` block: Payment Method Dimension (fct_payment.payment_method_cd), Adjustment Type Dimension (fct_adjustment.adjustment_type).

### 5.5 Base metrics

| Metric (unique_name) | Label | Folder | Dataset.column | Aggregation | Semi-additive | Format | Definition |
|---|---|---|---|---|---|---|---|
| Order Count | Order Count | Metrics - Orders | fct_order.order_key | count non-null |  | #,##0 | Number of orders. |
| Ordering Accounts | Ordering Accounts | Metrics - Orders | fct_order.buyer_account_key | count distinct |  | #,##0 | Distinct accounts that placed orders in the period. |
| m_fct_order_gross_price_amt_sum | Gross Price Amount | Metrics - Order Amounts | fct_order.gross_price_amt | sum |  | #,##0 | Gross price of orders. In local currency (yen for Japan, won for Korea): compare within a market, not across markets. |
| Total Order Value | Total Order Value | Metrics - Order Amounts | fct_order.total_order_value_amt | sum |  | #,##0 | Total order value. In local currency (yen for Japan, won for Korea): compare within a market, not across markets. |
| Order Discount Amount | Order Discount Amount | Metrics - Order Amounts | fct_order.discount_amt | sum |  | #,##0 | Discounts on orders (header total). In local currency (yen for Japan, won for Korea): compare within a market, not across markets. |
| Refund Amount | Refund Amount | Metrics - Order Amounts | fct_order.refund_amt | sum |  | #,##0 | Refunds on orders (header total). In local currency (yen for Japan, won for Korea): compare within a market, not across markets. |
| Total PV | Total PV | Metrics - Order Amounts | fct_order.total_pv_amt | sum |  | #,##0 | Total point value of orders. |
| Total BV | Total BV | Metrics - Order Amounts | fct_order.total_bv_amt | sum |  | #,##0 | Total business volume of orders. |
| Order Line Count | Order Line Count | Metrics - Lines | fct_order_lines.order_line_key | count non-null |  | #,##0 | Number of order lines. |
| Ordered Quantity | Ordered Quantity | Metrics - Lines | fct_order_lines.ordered_qty | sum |  | #,##0 | Units ordered. |
| Shipped Quantity | Shipped Quantity | Metrics - Lines | fct_order_lines.shipped_qty | sum |  | #,##0 | Units shipped. |
| Cancelled Quantity | Cancelled Quantity | Metrics - Lines | fct_order_lines.cancelled_qty | sum |  | #,##0 | Units cancelled. |
| Adjustment Count | Adjustment Count | Metrics - Adjustments | fct_adjustment.adjustment_key | count non-null |  | #,##0 | Number of adjustments (line or order level). |
| Adjustment Discount Amount | Adjustment Discount Amount | Metrics - Adjustments | fct_adjustment.discount_amt | sum |  | #,##0 | Discount amount from adjustments; slice by Adjustment Type. In local currency (yen for Japan, won for Korea): compare within a market, not across markets. |
| Payment Count | Payment Count | Metrics - Payments | fct_payment.payment_key | count non-null |  | #,##0 | Number of payment and refund records. |
| Payment Value Amount | Payment Value Amount | Metrics - Payments | fct_payment.payment_value_amt | sum |  | #,##0 | Payment value; slice by Payment Method. Includes refund records until transaction types are confirmed. In local currency (yen for Japan, won for Korea): compare within a market, not across markets. |
| Shipment Count | Shipment Count | Metrics - Shipments | fct_shipment.shipment_key | count non-null |  | #,##0 | Number of shipment (fulfillment) records. |
| Fulfilled Quantity | Fulfilled Quantity | Metrics - Shipments | fct_shipment.fulfilled_qty | sum |  | #,##0 | Units fulfilled. |
| Average Order to Ship Hours | Average Order to Ship Hours | Metrics - Shipments | fct_shipment.order_to_ship_hours | average |  | #,##0.0 | Average hours from order to shipment. |
| Repeat Buyers | Repeat Buyers | Metrics - Repeat Buyer | qds_repeat_buyer_monthly.repeat_buyer_flag | sum | last over repeat_buyer_date | #,##0 | Accounts that bought in 2 or more of the last 3 months (reporting month + prior 2). Shows the last month of a longer period (quarter, year). Do not filter on this measure directly; filter on its rate or on dates instead. |
| Buyers in Month | Buyers in Month | Metrics - Repeat Buyer | qds_repeat_buyer_monthly.buyer_flag | sum | last over repeat_buyer_date | #,##0 | Accounts with an order in the reporting month. Shows the last month of a longer period (quarter, year). Do not filter on this measure directly; filter on its rate or on dates instead. |
| Active Buyers 3M | Active Buyers (3-Month) | Metrics - Repeat Buyer | qds_repeat_buyer_monthly.active_3m_flag | sum | last over repeat_buyer_date | #,##0 | Accounts with an order in any of the last 3 months. Denominator for Repeat Buyer Rate. Shows the last month of a longer period (quarter, year). Do not filter on this measure directly; filter on its rate or on dates instead. |
| ABOs Eligible for Renewal | ABOs Eligible for Renewal | Metrics - Renewal | qds_renewal_monthly.eligible_flag | sum | last over renewal_date | #,##0 | Active ABOs at the end of the performance year being renewed (August month end). Shows the last month of a longer period (quarter, year). Do not filter on this measure directly; filter on its rate or on dates instead. |
| ABOs Renewed | ABOs Renewed | Metrics - Renewal | qds_renewal_monthly.renewed_flag | sum | last over renewal_date | #,##0 | Eligible ABOs renewed by the end of the month (within the 3-month grace period). Shows the last month of a longer period (quarter, year). Do not filter on this measure directly; filter on its rate or on dates instead. |
| ABOs Still Active | ABOs Still Active | Metrics - Renewal | qds_renewal_monthly.active_flag | sum | last over renewal_date | #,##0 | Eligible ABOs that are still active ABO accounts at the end of the month (alternative renewal signal). Shows the last month of a longer period (quarter, year). Do not filter on this measure directly; filter on its rate or on dates instead. |

### 5.6 Calculated metrics (MDX)

#### Average Order Value  (folder: Metrics - Order Amounts; format: #,##0)

Total Order Value / Order Count. In local currency (yen for Japan, won for Korea): compare within a market, not across markets.

```mdx
Divide([Measures].[Total Order Value], [Measures].[Order Count])
```

#### Lines per Order  (folder: Metrics - Lines; format: #,##0.00)

Order Line Count / Order Count.

```mdx
Divide([Measures].[Order Line Count], [Measures].[Order Count])
```

#### Repeat Buyer Rate  (folder: Metrics - Repeat Buyer; format: percent)

Repeat Buyers / Active Buyers (3-Month). Blank for the first two months of a market's order data (incomplete 3-month window). Shows the last month of a longer period. Use one calendar (calendar or fiscal) per query.

```mdx
Divide([Measures].[Repeat Buyers], [Measures].[Active Buyers 3M])
```

#### Repeat Buyer Rate LY  (folder: Metrics - Repeat Buyer; format: percent)

Repeat Buyer Rate for the same period one year earlier (Repeat Buyers / Active Buyers 3M, both a year back). Uses the fiscal year when a fiscal level is in the query, otherwise the calendar year; empty when there is no prior-year data. Use one calendar (calendar or fiscal) per query.

```mdx
CASE
  WHEN ISEMPTY([Measures].[Repeat Buyers]) OR ISEMPTY([Measures].[Active Buyers 3M]) THEN NULL
  WHEN NOT ISEMPTY((ParallelPeriod([Date_Dim].[Fiscal_Hierarchy].[fiscal_year], 1, [Date_Dim].[Fiscal_Hierarchy].CurrentMember), [Measures].[Repeat Buyers]))
    THEN (ParallelPeriod([Date_Dim].[Fiscal_Hierarchy].[fiscal_year], 1, [Date_Dim].[Fiscal_Hierarchy].CurrentMember), [Measures].[Repeat Buyers]) / (ParallelPeriod([Date_Dim].[Fiscal_Hierarchy].[fiscal_year], 1, [Date_Dim].[Fiscal_Hierarchy].CurrentMember), [Measures].[Active Buyers 3M])
  WHEN NOT ISEMPTY((ParallelPeriod([Date_Dim].[Date_Dim_Hierarchy].[year], 1, [Date_Dim].[Date_Dim_Hierarchy].CurrentMember), [Measures].[Repeat Buyers]))
    THEN (ParallelPeriod([Date_Dim].[Date_Dim_Hierarchy].[year], 1, [Date_Dim].[Date_Dim_Hierarchy].CurrentMember), [Measures].[Repeat Buyers]) / (ParallelPeriod([Date_Dim].[Date_Dim_Hierarchy].[year], 1, [Date_Dim].[Date_Dim_Hierarchy].CurrentMember), [Measures].[Active Buyers 3M])
  ELSE NULL
END
```

#### Repeat Buyer Rate YoY Change  (folder: Metrics - Repeat Buyer; format: percent)

Repeat Buyer Rate minus Repeat Buyer Rate LY, in percentage points (e.g. 1.5% = up 1.5 points). Empty when either year has no data. Use one calendar (calendar or fiscal) per query.

```mdx
CASE
  WHEN ISEMPTY([Measures].[Repeat Buyer Rate]) OR ISEMPTY([Measures].[Repeat Buyer Rate LY]) THEN NULL
  ELSE [Measures].[Repeat Buyer Rate] - [Measures].[Repeat Buyer Rate LY]
END
```

#### Renewal Rate  (folder: Metrics - Renewal; format: percent)

ABOs Renewed / ABOs Eligible for Renewal. Monthly through Sep-Nov; at performance-year level shows the November (final) rate. Blank for cohorts before renewal contract data exists in that market. Use one calendar (calendar or fiscal) per query.

```mdx
Divide([Measures].[ABOs Renewed], [Measures].[ABOs Eligible for Renewal])
```

#### Renewal Rate LY  (folder: Metrics - Renewal; format: percent)

Renewal Rate for the same period one year earlier (ABOs Renewed / ABOs Eligible, both a year back: the prior renewal cohort). Uses the fiscal year when a fiscal level is in the query, otherwise the calendar year; empty when there is no prior-year data. Use one calendar (calendar or fiscal) per query.

```mdx
CASE
  WHEN ISEMPTY([Measures].[ABOs Renewed]) OR ISEMPTY([Measures].[ABOs Eligible for Renewal]) THEN NULL
  WHEN NOT ISEMPTY((ParallelPeriod([Date_Dim].[Fiscal_Hierarchy].[fiscal_year], 1, [Date_Dim].[Fiscal_Hierarchy].CurrentMember), [Measures].[ABOs Renewed]))
    THEN (ParallelPeriod([Date_Dim].[Fiscal_Hierarchy].[fiscal_year], 1, [Date_Dim].[Fiscal_Hierarchy].CurrentMember), [Measures].[ABOs Renewed]) / (ParallelPeriod([Date_Dim].[Fiscal_Hierarchy].[fiscal_year], 1, [Date_Dim].[Fiscal_Hierarchy].CurrentMember), [Measures].[ABOs Eligible for Renewal])
  WHEN NOT ISEMPTY((ParallelPeriod([Date_Dim].[Date_Dim_Hierarchy].[year], 1, [Date_Dim].[Date_Dim_Hierarchy].CurrentMember), [Measures].[ABOs Renewed]))
    THEN (ParallelPeriod([Date_Dim].[Date_Dim_Hierarchy].[year], 1, [Date_Dim].[Date_Dim_Hierarchy].CurrentMember), [Measures].[ABOs Renewed]) / (ParallelPeriod([Date_Dim].[Date_Dim_Hierarchy].[year], 1, [Date_Dim].[Date_Dim_Hierarchy].CurrentMember), [Measures].[ABOs Eligible for Renewal])
  ELSE NULL
END
```

#### Renewal Rate YoY Change  (folder: Metrics - Renewal; format: percent)

Renewal Rate minus Renewal Rate LY, in percentage points (e.g. 1.5% = up 1.5 points). Empty when either year has no data. Use one calendar (calendar or fiscal) per query.

```mdx
CASE
  WHEN ISEMPTY([Measures].[Renewal Rate]) OR ISEMPTY([Measures].[Renewal Rate LY]) THEN NULL
  ELSE [Measures].[Renewal Rate] - [Measures].[Renewal Rate LY]
END
```

#### ABO Retention Rate  (folder: Metrics - Renewal; format: percent)

ABOs Still Active / ABOs Eligible for Renewal: share of eligible ABOs still active at month end (alternative to the contract-based Renewal Rate).

```mdx
Divide([Measures].[ABOs Still Active], [Measures].[ABOs Eligible for Renewal])
```


## 6. Usage guidance to carry in descriptions
- "Last month of the period" measures (repeat-buyer and renewal counts): do not filter on these counts (a HAVING on a semi-additive measure fails in the engine); filter on the rate or on dates.
- Use one calendar (calendar or fiscal) per query; mixing both hierarchies in one query produces impossible combinations and blank LY values.

## 7. In scope / out of scope
- **In scope:** order star (5 facts), account (SCD2), market, date (calendar + fiscal), party via bridge, Repeat Buyer, Renewal, retention, LY / YoY for both rates, Order Type.
- **Out of scope (not modeled):** currency conversion; order-line item / product dimension; sponsor (role-played account); bonus tables; event dates other than order date (payment date, fulfilled date — can be added later as role-played dates); party name/email/phone/address-line tables; the operational reporting use case (spec pending).

## 8. Verified facts (from the deployed reference model)
- Orders: Japan 51,303,372 + Korea 71,587,362 = 122,890,734 (one row per order_key).
- 1,203 orders (4 accounts) match no account version (Unmatched); 27,639 Korea orders belong to accounts with no recorded type (Not Recorded).
- Point-in-time account type: Japan has 47.7M orders by ABOs at order time vs 42.8M by current type.
- Buyers in Month equals distinct ordering accounts for the month; Active Buyers 3M equals distinct ordering accounts over the 3-month window; Repeat Buyers reconciles by inclusion-exclusion.
- Renewal cohorts: Japan ~95–96% (FY 2025–2026), Korea ~70–72%; Korea FY 2027 cohort ~96% (open question).

## 9. Open questions (do not block generation)
Which order statuses / types count as a purchase; renewal contract-type definition; Korea FY 2027 jump; contract history before FY 2023 (Japan); order volume vs the brief's 29.2M; time-zone basis (order_ts vs order_local_datetime) for the SCD2 join.

## Appendix A — Query dataset SQL (authoritative)

### qds_order  (label: Order (account resolved); connection: con_amw-semantic-layer-poc-dev_order_mart)

One row per order with the account version in effect at order time (SCD2 range join resolved here). Backs the Order dimension.

Columns: order_key (string), affiliate_id (long), order_date (date), order_status (string), currency_cd (string), sales_channel_cd (string), order_type (string), account_key (long)

```sql
SELECT
  o.order_key,
  SAFE_CAST(o.affiliate_cd AS INT64) AS affiliate_id,
  o.order_date,
  o.order_status,
  o.currency_cd,
  o.sales_channel_cd,
  CASE
    WHEN o.is_registration_order IS TRUE THEN 'REGISTRATION'
    WHEN o.is_withholding_tax_order IS TRUE THEN 'WHT_ORDER'
    WHEN o.is_renewal_order IS TRUE THEN 'RENEWAL_ORDER'
    WHEN o.is_downgrade_order IS TRUE THEN 'RENEWAL_ORDER'
    WHEN o.is_upgrade_order IS TRUE THEN 'RENEWAL_ORDER'
    WHEN o.is_replacement_order IS TRUE THEN 'REPLACEMENT_ORDER'
    WHEN o.is_repair_order IS TRUE THEN 'REPAIR_ORDER'
    WHEN o.is_normal_order IS TRUE THEN 'NORMAL_ORDER'
    WHEN o.is_donation_order IS TRUE THEN 'DONATION_ORDER'
    WHEN o.is_service_order IS TRUE THEN 'SERVICE_ORDER'
    WHEN o.is_impersonation_order IS TRUE THEN 'IMPERSONATION_ORDER'
    WHEN o.is_pre_order IS TRUE THEN 'PREORDER'
    WHEN o.is_subscription_order IS TRUE THEN 'SUBSCRIPTION_ORDER'
    WHEN o.is_back_order IS TRUE THEN 'BACK_ORDER'
    ELSE 'NORMAL_ORDER'
  END AS order_type,
  COALESCE(a.account_key, -1) AS account_key
FROM `amw-semantic-layer-poc-dev.order_mart.fct_order` o
LEFT JOIN `amw-semantic-layer-poc-dev.account_mart.dim_account` a
  ON  a.affiliate_id = SAFE_CAST(o.affiliate_cd AS INT64)
  AND a.account_id   = o.ordering_account_id
  AND CAST(o.order_ts AS DATETIME) >= CAST(a.valid_from_ts AS DATETIME)
  AND CAST(o.order_ts AS DATETIME) <  CAST(a.valid_to_ts AS DATETIME)
WHERE TRUE
QUALIFY ROW_NUMBER() OVER (PARTITION BY o.order_key ORDER BY a.valid_from_ts DESC) = 1
```

### qds_account  (label: Account (SCD2 versions); connection: con_amw-semantic-layer-poc-dev_order_mart)

All account versions plus an Unknown (-1) member; adds the current account type on every version.

Columns: account_key (long), affiliate_id (long), account_id (long), account_label (string), account_type_cd (string), account_type_desc (string), account_status_name (string), business_nature_name (string), segment_name (string), current_account_type_desc (string)

```sql
/* Labels: 'Unmatched' = the model could not link the record (the -1 member);
   'Not Recorded' = the account exists but the source holds no value (UNK or blank). */
SELECT
  a.account_key,
  a.affiliate_id,
  a.account_id,
  CAST(a.account_id AS STRING) AS account_label,
  COALESCE(a.account_type_cd, 'UNK') AS account_type_cd,
  COALESCE(NULLIF(NULLIF(TRIM(a.account_type_desc), ''), 'UNK'), 'Not Recorded') AS account_type_desc,
  COALESCE(NULLIF(NULLIF(TRIM(a.account_status_name), ''), 'UNK'), 'Not Recorded') AS account_status_name,
  COALESCE(NULLIF(NULLIF(TRIM(a.business_nature_name), ''), 'UNK'), 'Not Recorded') AS business_nature_name,
  COALESCE(NULLIF(NULLIF(TRIM(a.segment_name), ''), 'UNK'), 'Not Recorded') AS segment_name,
  COALESCE(NULLIF(NULLIF(TRIM(MAX(IF(a.is_current, a.account_type_desc, NULL)) OVER (PARTITION BY a.affiliate_id, a.account_id)), ''), 'UNK'), 'Not Recorded') AS current_account_type_desc
FROM `amw-semantic-layer-poc-dev.account_mart.dim_account` a
UNION ALL
SELECT -1, -1, -1, 'Unmatched', '-1', 'Unmatched', 'Unmatched', 'Unmatched', 'Unmatched', 'Unmatched'
```

### qds_account_party  (label: Account-Party Bridge; connection: con_amw-semantic-layer-poc-dev_order_mart)

Many-to-many bridge between accounts and parties (people). One row per active account-party link, so a joint account has one row per holder. Accounts with no link map to the Unknown (-1) party.

Columns: affiliate_id (long), account_id (long), party_id (long)

```sql
WITH links AS (   /* active account-party links; joint accounts have 2+ rows */
  SELECT DISTINCT b.affiliate_id, b.account_id, SAFE_CAST(b.ssr_party_id AS INT64) AS party_id
  FROM `amw-semantic-layer-poc-dev.account_mart.bridge_account_party` b
  JOIN `amw-semantic-layer-poc-dev.account_mart.dim_party` p
    ON p.ssr_party_id = b.ssr_party_id AND p.is_current
  WHERE NOT COALESCE(b.is_deleted_link, FALSE) AND b.affiliate_id > 0 AND b.account_id > 0
),
accts AS (   /* every account, so accounts with no party link still roll up (to Unknown) */
  SELECT DISTINCT affiliate_id, account_id
  FROM `amw-semantic-layer-poc-dev.account_mart.dim_account`
  WHERE affiliate_id > 0 AND account_id > 0
)
SELECT a.affiliate_id, a.account_id, COALESCE(l.party_id, -1) AS party_id
FROM accts a
LEFT JOIN links l ON l.affiliate_id = a.affiliate_id AND l.account_id = a.account_id
UNION ALL
SELECT -1, -1, -1
```

### qds_party  (label: Party (current attributes); connection: con_amw-semantic-layer-poc-dev_order_mart)

One row per party (person) with current, non-identifying attributes: type, gender, age band, marital status, nationality, home region and city. No names, contact details or street addresses. Includes an Unknown (-1) member.

Columns: party_id (long), party_type (string), gender (string), age_band (string), age_band_sort (long), marital_status (string), nationality (string), address_country (string), region (string), city (string)

```sql
/* Labels: 'Unmatched' = no party could be linked (the -1 member, e.g. accounts with no party link);
   'Not Recorded' = the party exists but the source holds no value (UNK or blank). */
WITH p AS (   /* current version of each party */
  SELECT SAFE_CAST(ssr_party_id AS INT64) AS party_id,
         party_type_desc, gender_desc, date_of_birth, is_date_of_birth_known,
         marital_status_desc, nationality_country_name
  FROM `amw-semantic-layer-poc-dev.account_mart.dim_party`
  WHERE is_current
  QUALIFY ROW_NUMBER() OVER (PARTITION BY ssr_party_id ORDER BY valid_from_ts DESC) = 1
),
addr AS (   /* one current, active address per party: primary first, then preferred */
  SELECT SAFE_CAST(ssr_party_id AS INT64) AS party_id, country_code, state_cd, city_name
  FROM `amw-semantic-layer-poc-dev.account_mart.dim_party_address`
  WHERE is_current AND is_active
  QUALIFY ROW_NUMBER() OVER (PARTITION BY ssr_party_id
          ORDER BY IF(is_primary, 0, 1), IF(is_preferred, 0, 1), valid_from_ts DESC) = 1
),
ages AS (
  SELECT p.*,
         IF(COALESCE(p.is_date_of_birth_known, FALSE) AND p.date_of_birth IS NOT NULL,
            DATE_DIFF(CURRENT_DATE(), p.date_of_birth, YEAR)
              - IF(FORMAT_DATE('%m%d', CURRENT_DATE()) < FORMAT_DATE('%m%d', p.date_of_birth), 1, 0),
            NULL) AS age
  FROM p
)
SELECT
  g.party_id,
  COALESCE(NULLIF(NULLIF(TRIM(g.party_type_desc), ''), 'UNK'), 'Not Recorded')          AS party_type,
  COALESCE(NULLIF(NULLIF(TRIM(g.gender_desc), ''), 'UNK'), 'Not Recorded')              AS gender,
  CASE WHEN g.age IS NULL OR g.age < 0 OR g.age > 110 THEN 'Not Recorded'
       WHEN g.age < 20 THEN 'Under 20'
       WHEN g.age < 30 THEN '20-29'
       WHEN g.age < 40 THEN '30-39'
       WHEN g.age < 50 THEN '40-49'
       WHEN g.age < 60 THEN '50-59'
       WHEN g.age < 70 THEN '60-69'
       ELSE '70+' END                             AS age_band,
  CASE WHEN g.age IS NULL OR g.age < 0 OR g.age > 110 THEN 99
       WHEN g.age < 20 THEN 1 WHEN g.age < 30 THEN 2 WHEN g.age < 40 THEN 3
       WHEN g.age < 50 THEN 4 WHEN g.age < 60 THEN 5 WHEN g.age < 70 THEN 6
       ELSE 7 END                                 AS age_band_sort,
  COALESCE(NULLIF(NULLIF(TRIM(g.marital_status_desc), ''), 'UNK'), 'Not Recorded')      AS marital_status,
  COALESCE(NULLIF(NULLIF(TRIM(g.nationality_country_name), ''), 'UNK'), 'Not Recorded') AS nationality,
  COALESCE(NULLIF(NULLIF(TRIM(a.country_code), ''), 'UNK'), 'Not Recorded')                 AS address_country,
  COALESCE(NULLIF(NULLIF(TRIM(a.state_cd), ''), 'UNK'), 'Not Recorded')                 AS region,
  COALESCE(NULLIF(NULLIF(TRIM(a.city_name), ''), 'UNK'), 'Not Recorded')                AS city
FROM ages g
LEFT JOIN addr a ON a.party_id = g.party_id
WHERE g.party_id IS NOT NULL
UNION ALL
SELECT -1, 'Unmatched', 'Unmatched', 'Unmatched', 100, 'Unmatched', 'Unmatched', 'Unmatched', 'Unmatched', 'Unmatched'
```

### qds_repeat_buyer_monthly  (label: Repeat Buyer Monthly; connection: con_amw-semantic-layer-poc-dev_order_mart)

Account x reporting month: buyer months in the rolling 3-month window (reporting month + prior 2), with the account version at month end from the monthly snapshot.

Columns: affiliate_id (long), account_id (long), month_date (date), buyer_months_3m (long), buyer_flag (long), repeat_buyer_flag (long), active_3m_flag (long), account_key (long)

```sql
WITH buys AS (
  SELECT DISTINCT
    SAFE_CAST(o.affiliate_cd AS INT64) AS affiliate_id,
    o.ordering_account_id              AS account_id,
    DATE_TRUNC(o.order_date, MONTH)    AS buy_month
  FROM `amw-semantic-layer-poc-dev.order_mart.fct_order` o
  WHERE o.ordering_account_id IS NOT NULL
),
bounds AS (SELECT MAX(buy_month) AS max_month FROM buys),
starts AS (   /* first month of order data per market */
  SELECT affiliate_id, MIN(buy_month) AS min_month FROM buys GROUP BY 1
),
win AS (
  SELECT b.affiliate_id, b.account_id, b.buy_month,
         DATE_ADD(b.buy_month, INTERVAL k MONTH) AS report_month
  FROM buys b, UNNEST([0, 1, 2]) AS k
),
agg AS (
  SELECT w.affiliate_id, w.account_id, w.report_month,
         COUNT(DISTINCT w.buy_month)                 AS buyer_months_3m,
         MAX(IF(w.buy_month = w.report_month, 1, 0)) AS buyer_flag
  FROM win w CROSS JOIN bounds
  WHERE w.report_month <= bounds.max_month
  GROUP BY 1, 2, 3
)
SELECT
  g.affiliate_id,
  g.account_id,
  g.report_month                   AS month_date,
  g.buyer_months_3m,
  g.buyer_flag,
  /* NULL for the first two months of a market's order data: the 3-month window is incomplete */
  IF(g.report_month >= DATE_ADD(st.min_month, INTERVAL 2 MONTH),
     IF(g.buyer_months_3m >= 2, 1, 0), NULL) AS repeat_buyer_flag,
  IF(g.report_month >= DATE_ADD(st.min_month, INTERVAL 2 MONTH), 1, NULL) AS active_3m_flag,
  COALESCE(s.account_key, -1)      AS account_key
FROM agg g
JOIN starts st ON st.affiliate_id = g.affiliate_id
LEFT JOIN `amw-semantic-layer-poc-dev.account_mart.dim_account_monthly_snapshot` s
  ON  s.affiliate_id = g.affiliate_id
  AND s.account_id   = g.account_id
  AND s.snapshot_month_key = EXTRACT(YEAR FROM g.report_month) * 100 + EXTRACT(MONTH FROM g.report_month)
WHERE TRUE
QUALIFY ROW_NUMBER() OVER (PARTITION BY g.affiliate_id, g.account_id, g.report_month ORDER BY s.valid_from_ts DESC) = 1
```

### qds_renewal_monthly  (label: Renewal Monthly; connection: con_amw-semantic-layer-poc-dev_order_mart)

Eligible ABOs (active ABO at the August month-end snapshot) x Sep-Nov grace months. renewed_flag = RENEWAL/AUTO_RENEWAL contract covering the next period signed by month end; active_flag = still an active ABO at month end.

Columns: affiliate_id (long), account_id (long), account_key (long), month_date (date), eligible_flag (long), renewed_flag (long), active_flag (long)

```sql
WITH elig AS (
  SELECT s.affiliate_id, s.account_id, s.account_key, s.snapshot_date AS py_end
  FROM `amw-semantic-layer-poc-dev.account_mart.dim_account_monthly_snapshot` s
  WHERE EXTRACT(MONTH FROM s.snapshot_date) = 8
    AND s.affiliate_id IN (70, 180)
    AND s.account_type_cd = 'I'   /* I = Amway Business (ABO), verified */
    AND s.is_active
),
months AS (
  SELECT e.*, DATE_ADD(DATE_ADD(e.py_end, INTERVAL 1 DAY), INTERVAL k MONTH) AS month_date
  FROM elig e, UNNEST([0, 1, 2]) AS k
),
ren AS (   /* renewal contracts: signed date, falling back to accepted date */
  SELECT c.affiliate_id, c.account_id, c.end_date,
         IF(c.signed_date > DATE '1900-01-01', c.signed_date, c.accepted_date) AS eff_date
  FROM `amw-semantic-layer-poc-dev.account_mart.fct_account_contract` c
  WHERE c.contract_type_cd IN ('RENEWAL', 'AUTO_RENEWAL')
    AND c.affiliate_id IN (70, 180)
),
base AS (
SELECT
  m.affiliate_id,
  m.account_id,
  m.account_key,
  m.month_date,
  m.py_end,
  1 AS eligible_flag,
  MAX(IF(r.account_id IS NOT NULL, 1, 0)) AS renewed_flag,   /* renewal contract covering the next period, signed by month end */
  MAX(IF(s.is_active AND s.account_type_cd = 'I', 1, 0)) AS active_flag   /* still an active ABO at month end */
FROM months m
LEFT JOIN ren r
  ON  r.affiliate_id = m.affiliate_id
  AND r.account_id   = m.account_id
  AND r.end_date > m.py_end
  AND r.eff_date > DATE '1900-01-01'
  AND r.eff_date < DATE_ADD(m.month_date, INTERVAL 1 MONTH)
LEFT JOIN `amw-semantic-layer-poc-dev.account_mart.dim_account_monthly_snapshot` s
  ON  s.affiliate_id = m.affiliate_id
  AND s.account_id   = m.account_id
  AND s.snapshot_month_key = EXTRACT(YEAR FROM m.month_date) * 100 + EXTRACT(MONTH FROM m.month_date)
WHERE m.month_date <= CURRENT_DATE()
GROUP BY 1, 2, 3, 4, 5
)
SELECT
  b.affiliate_id,
  b.account_id,
  b.account_key,
  b.month_date,
  b.eligible_flag,
  /* NULL (not 0) when the market has no renewal contracts at all for this cohort:
     contract history does not reach back that far, so the rate is unknown, not 0% */
  IF(SUM(b.renewed_flag) OVER (PARTITION BY b.affiliate_id, b.py_end) = 0, NULL, b.renewed_flag) AS renewed_flag,
  b.active_flag
FROM base b
```

### dim_date  (label: dim_date; connection: con_amw-semantic-layer-poc-dev_dates_mart)



Columns: all dim_date columns (see DDL)

```sql
/* Only the years the data covers: FY 2017 (from 1 Sep 2016) through the end of the current fiscal year (31 Aug). */
SELECT *
FROM `amw-semantic-layer-poc-dev.dates_mart.dim_date`
WHERE full_date >= DATE '2016-09-01'
  AND full_date <= DATE(EXTRACT(YEAR FROM CURRENT_DATE()) + IF(EXTRACT(MONTH FROM CURRENT_DATE()) >= 9, 1, 0), 8, 31)
```

