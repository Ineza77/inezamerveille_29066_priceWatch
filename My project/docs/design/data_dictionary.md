# Data Dictionary – PriceWatch Rwanda (logical design)

Oracle data types and sizes are left out on purpose; they are added in Phase IV. **Required** = the column cannot be empty. **Unique** = no two rows may share the value.

Crow's-foot ERD: see `erd.png`.

## PROVINCE
One of Rwanda's 5 provinces (Kigali City counts as one).

| Column | Key | Required | Unique | Meaning |
|---|---|---|---|---|
| province_id | PK | Yes | Yes | Unique number identifying the province. |
| province_name |  | Yes | Yes | Name of the province, e.g. Western Province. |

## DISTRICT
A district inside a province (29 values in the data, incl. 1 placeholder).

| Column | Key | Required | Unique | Meaning |
|---|---|---|---|---|
| district_id | PK | Yes | Yes | Unique number identifying the district. |
| province_id | FK → PROVINCE | Yes | No | Province the district belongs to. |
| district_name |  | Yes | Unique within a province | Name of the district, e.g. Gicumbi. |

## MARKET
A physical market where prices are collected (109 in the data).

| Column | Key | Required | Unique | Meaning |
|---|---|---|---|---|
| market_id | PK | Yes | Yes | Market number given by WFP in the source file. |
| district_id | FK → DISTRICT | Yes | No | District where the market is located. |
| market_name |  | Yes | Yes | Name of the market, e.g. Kigali, Gihembe (Camp). |
| latitude |  | Yes | No | Approximate north-south position (negative in Rwanda). |
| longitude |  | Yes | No | Approximate east-west position. |

## CATEGORY
Food or product group (8 values), e.g. cereals and tubers.

| Column | Key | Required | Unique | Meaning |
|---|---|---|---|---|
| category_id | PK | Yes | Yes | Unique number identifying the category. |
| category_name |  | Yes | Yes | Name of the category. |

## UNIT
Unit in which a price is quoted (4 values: KG, L, Unit, Sack).

| Column | Key | Required | Unique | Meaning |
|---|---|---|---|---|
| unit_id | PK | Yes | Yes | Unique number identifying the unit. |
| unit_code |  | Yes | Yes | Unit as written in the source, e.g. KG. |

## COMMODITY
A product whose price is monitored (65 in the data).

| Column | Key | Required | Unique | Meaning |
|---|---|---|---|---|
| commodity_id | PK | Yes | Yes | Commodity number given by WFP in the source file. |
| category_id | FK → CATEGORY | Yes | No | Category of the product. |
| unit_id | FK → UNIT | Yes | No | Unit in which this product is priced. |
| commodity_name |  | Yes | Yes | Name of the product, e.g. Maize, Beans (dry). |

## PRICE_TYPE
Kind of price: Retail or Wholesale.

| Column | Key | Required | Unique | Meaning |
|---|---|---|---|---|
| price_type_id | PK | Yes | Yes | Unique number identifying the price type. |
| price_type_name |  | Yes | Yes | Retail or Wholesale. |

## PRICE_FLAG
Quality flag attached to a price: actual or aggregate.

| Column | Key | Required | Unique | Meaning |
|---|---|---|---|---|
| flag_id | PK | Yes | Yes | Unique number identifying the flag. |
| flag_code |  | Yes | Yes | Flag as written in the source: actual or aggregate. |

## PRICE_RECORD
One price observation: one commodity, one market, one month, one price type.

| Column | Key | Required | Unique | Meaning |
|---|---|---|---|---|
| price_id | PK | Yes | Yes | Generated number identifying the observation. |
| market_id | FK → MARKET | Yes | No | Market where the price was collected. |
| commodity_id | FK → COMMODITY | Yes | No | Product the price is for. |
| price_type_id | FK → PRICE_TYPE | Yes | No | Retail or Wholesale. |
| price_date |  | Yes | No | Month of the observation (the 15th of the month in the source). Together with market_id, commodity_id and price_type_id it must be unique. |
| currency_code |  | Yes | No | Currency of price; RWF in this dataset. |
| price |  | Yes | No | Price in Rwandan francs per unit. |
| usd_price |  | Yes | No | Price in US dollars as reported by WFP. |

## PRICE_RECORD_FLAG
Junction table: links a price record to its flag(s). A record can have 'actual' and 'aggregate' together.

| Column | Key | Required | Unique | Meaning |
|---|---|---|---|---|
| price_id | PK, FK → PRICE_RECORD | Yes | Part of composite key | Price record that carries the flag. |
| flag_id | PK, FK → PRICE_FLAG | Yes | Part of composite key | Flag carried by the record. |

## PRICE_ALERT
System table (from Phase I): a price spike detected by PL/SQL, with its review and decision. Not in the raw CSV.

| Column | Key | Required | Unique | Meaning |
|---|---|---|---|---|
| alert_id | PK | Yes | Yes | Generated number identifying the alert. |
| price_id | FK → PRICE_RECORD | Yes | Yes | The price that triggered the alert (one alert at most per price). |
| avg_prev_3m |  | Yes | No | Average price of the previous 3 months used for the comparison. |
| pct_increase |  | Yes | No | Percentage by which the price is above that average. |
| alert_status |  | Yes | No | OPEN, CONFIRMED, FALSE ALARM or CLOSED. |
| cause |  | No | No | Likely cause written by the analyst. |
| recommendation |  | No | No | Analyst's recommendation. |
| decision |  | No | No | Manager's decision on the response. |
| created_at |  | Yes | No | Date and time the alert was created. |
| closed_at |  | No | No | Date and time the alert was closed. |

## AUDIT_LOG
System table (from Phase I): trigger-written history of changes. Not in the raw CSV; it has no foreign key because it can log changes of any table.

| Column | Key | Required | Unique | Meaning |
|---|---|---|---|---|
| log_id | PK | Yes | Yes | Generated number identifying the log entry. |
| table_name |  | Yes | No | Table that was changed. |
| record_id |  | Yes | No | Key of the changed row. |
| action |  | Yes | No | INSERT, UPDATE or DELETE. |
| old_value |  | No | No | Value before the change. |
| new_value |  | No | No | Value after the change. |
| changed_by |  | Yes | No | User who made the change. |
| changed_at |  | Yes | No | Date and time of the change. |

## Relationships (cardinality and optionality)

| Parent | Child | Cardinality | Rule |
|---|---|---|---|
| PROVINCE | DISTRICT | 1 : many | A province has one or more districts; a district belongs to exactly one province. |
| DISTRICT | MARKET | 1 : many | A district has one or more markets; a market is in exactly one district. |
| CATEGORY | COMMODITY | 1 : many | A category has one or more commodities; a commodity has exactly one category. |
| UNIT | COMMODITY | 1 : many | A unit is used by one or more commodities; a commodity has exactly one unit. |
| MARKET | PRICE_RECORD | 1 : 0..many | A market may have no, one or many prices; a price belongs to exactly one market. |
| COMMODITY | PRICE_RECORD | 1 : 0..many | A commodity may have no, one or many prices; a price is for exactly one commodity. |
| PRICE_TYPE | PRICE_RECORD | 1 : 0..many | A price type may have no, one or many prices; a price has exactly one type. |
| PRICE_RECORD | PRICE_RECORD_FLAG | 1 : 1..many | A price has at least one flag row. |
| PRICE_FLAG | PRICE_RECORD_FLAG | 1 : 0..many | A flag may be used by no, one or many prices. (PRICE_RECORD ↔ PRICE_FLAG is many-to-many, resolved by the junction table.) |
| PRICE_RECORD | PRICE_ALERT | 1 : 0..1 | A price raises no alert or one alert; an alert belongs to exactly one price. |
