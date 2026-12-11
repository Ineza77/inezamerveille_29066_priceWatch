# Normalization – PriceWatch Rwanda

Source: `data/raw/wfp_food_prices_rwa.csv` (157,793 rows, 16 columns). All rows below are **real rows** taken from that file. Surrogate keys such as `price_id` and the lookup IDs (`province_id`, `unit_id`, …) are illustrative numbers; Oracle will generate the real ones in Phase IV.

**What one record is:** one price of one commodity in one market in one month for one price type.

## 1. Entities identified (Task 3)
| Entity (table) | Why it exists |
|---|---|
| PROVINCE | repeated text `admin1` (5 values) |
| DISTRICT | `admin2` (29 values incl. 1 placeholder); belongs to one province |
| MARKET | repeated block market + coordinates + location (109 markets) |
| CATEGORY | repeated text `category` (8 values) |
| UNIT | repeated text `unit` (4 values) |
| COMMODITY | repeated block commodity name + category + unit (65 commodities) |
| PRICE_TYPE | repeated text `pricetype` (2 values) |
| PRICE_FLAG | list inside `priceflag` (`actual`, `aggregate`) |
| PRICE_RECORD | the price observation itself (157,793 rows) |
| PRICE_RECORD_FLAG | **junction table**: one price can carry several flags (e.g. `actual,aggregate`) and one flag applies to many prices – a many-to-many relationship |
| PRICE_ALERT | *(from Phase I, created by the system, not from the CSV)* spike alerts for a price record |
| AUDIT_LOG | *(from Phase I, created by triggers, not from the CSV)* record of changes |

That is **12 related tables** (10 from the CSV + 2 system tables).

## 2. UNF – Unnormalised form
The CSV is wide: every price row repeats the market block, the location block, the commodity block, and `priceflag` holds a **list** in one cell. As a nested record, one row looks like this (real row, Gihembe market):

```json
{ "date": "2020-06-15", "pricetype": "Retail", "currency": "RWF", "price": 303.57, "usdprice": 0.32,
  "market": { "market_id": 2355, "name": "Gihembe (Camp)", "latitude": -1.6, "longitude": 30.08,
              "district": "Gicumbi", "province": "Northern Province" },
  "commodity": { "commodity_id": 51, "name": "Maize", "category": "cereals and tubers", "unit": "KG" },
  "priceflags": ["actual", "aggregate"] }
```

Five real rows in their wide form (columns `latitude`, `longitude`, `currency` left out only to fit the page):

| date | market_id | market | admin2 | admin1 | commodity_id | commodity | category | unit | priceflag | pricetype | price | usdprice |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2000-01-15 | 1076 | Kigali | Nyarugenge | Kigali City | 51 | Maize | cereals and tubers | KG | actual | Wholesale | 206.11 | 0.6 |
| 2000-01-15 | 1076 | Kigali | Nyarugenge | Kigali City | 50 | Beans | pulses and nuts | KG | actual | Wholesale | 108.02 | 0.32 |
| 2008-01-15 | 1063 | Gisenyi | Administrative unit not available | Western Province | 68 | Cassava | cereals and tubers | KG | actual | Retail | 210 | 0.39 |
| 2020-06-15 | 2355 | Gihembe (Camp) | Gicumbi | Northern Province | 51 | Maize | cereals and tubers | KG | actual,aggregate | Retail | 303.57 | 0.32 |
| 2020-06-15 | 2355 | Gihembe (Camp) | Gicumbi | Northern Province | 76 | Maize flour | cereals and tubers | KG | actual,aggregate | Retail | 546.92 | 0.58 |

**Problems:** `priceflag` is a repeating group (`actual,aggregate` in 6,520 rows); market and commodity details are repeated thousands of times.

## 3. 1NF – First Normal Form
**Dependency removed: repeating group.** `priceflag` held a list of values in one cell, so it is split into one row per flag. Every column now holds one single value. Key: `(date, market_id, commodity_id, pricetype, priceflag)` – checked on the data: `(date, market_id, commodity_id, pricetype)` has 0 duplicates in 157,793 rows.

Real rows (the Gihembe `Maize` row, in the last two lines, becomes two rows):

| date | market_id | market | admin2 | admin1 | commodity_id | commodity | category | unit | priceflag | pricetype | price | usdprice |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2000-01-15 | 1076 | Kigali | Nyarugenge | Kigali City | 51 | Maize | cereals and tubers | KG | actual | Wholesale | 206.11 | 0.6 |
| 2008-01-15 | 1063 | Gisenyi | Administrative unit not available | Western Province | 68 | Cassava | cereals and tubers | KG | actual | Retail | 210 | 0.39 |
| 2020-06-15 | 2355 | Gihembe (Camp) | Gicumbi | Northern Province | 51 | Maize | cereals and tubers | KG | actual | Retail | 303.57 | 0.32 |
| 2020-06-15 | 2355 | Gihembe (Camp) | Gicumbi | Northern Province | 51 | Maize | cereals and tubers | KG | aggregate | Retail | 303.57 | 0.32 |

## 4. 2NF – Second Normal Form
**Dependencies removed: partial dependencies** on part of the composite key. Four splits:

1. `market`, `latitude`, `longitude`, `admin2`, `admin1` depend only on `market_id`, so they move to **MARKET**.
2. `commodity`, `category`, `unit` depend only on `commodity_id` (checked: each commodity has exactly one category and one unit), so they move to **COMMODITY**.
3. `price`, `usdprice`, `currency` depend only on `(date, market_id, commodity_id, pricetype)` and not on the flag, so they move to **PRICE_RECORD** with a surrogate key `price_id`.
4. What is left of the flag becomes **PRICE_RECORD_FLAG** `(price_id, flag)`.

**MARKET**

| market_id | market | latitude | longitude | admin2 | admin1 |
|---|---|---|---|---|---|
| 1076 | Kigali | -1.95 | 30.06 | Nyarugenge | Kigali City |
| 1063 | Gisenyi | -1.7 | 29.26 | Administrative unit not available | Western Province |
| 2355 | Gihembe (Camp) | -1.6 | 30.08 | Gicumbi | Northern Province |

**COMMODITY**

| commodity_id | commodity | category | unit |
|---|---|---|---|
| 51 | Maize | cereals and tubers | KG |
| 50 | Beans | pulses and nuts | KG |
| 68 | Cassava | cereals and tubers | KG |
| 76 | Maize flour | cereals and tubers | KG |

**PRICE_RECORD**

| price_id | date | market_id | commodity_id | pricetype | currency | price | usdprice |
|---|---|---|---|---|---|---|---|
| 1 | 2000-01-15 | 1076 | 51 | Wholesale | RWF | 206.11 | 0.6 |
| 2 | 2000-01-15 | 1076 | 50 | Wholesale | RWF | 108.02 | 0.32 |
| 3 | 2008-01-15 | 1063 | 68 | Retail | RWF | 210 | 0.39 |
| 4 | 2020-06-15 | 2355 | 51 | Retail | RWF | 303.57 | 0.32 |
| 5 | 2020-06-15 | 2355 | 76 | Retail | RWF | 546.92 | 0.58 |

**PRICE_RECORD_FLAG**

| price_id | flag |
|---|---|
| 4 | actual |
| 4 | aggregate |
| 5 | actual |
| 5 | aggregate |
| 3 | actual |

## 5. 3NF – Third Normal Form
**Dependencies removed: transitive dependencies** (a non-key column depending on another non-key column). Splits:

1. In MARKET, `market_id → admin2 → admin1` (a market's district decides its province), so province and district move to **DISTRICT** and **PROVINCE**.
2. In COMMODITY, `commodity_id → category` and `commodity_id → unit`: category text and unit text become their own tables **CATEGORY** and **UNIT**, referenced by keys.
3. In PRICE_RECORD, `pricetype` text becomes **PRICE_TYPE**; in the junction table the flag text becomes **PRICE_FLAG** referenced by `flag_id`.
4. `usdprice` stays in PRICE_RECORD. It is a value reported by WFP and it cannot be recomputed exactly from the other columns (see dataset card, check 12), so it is not a dependency we can remove. `currency` stays as `currency_code` because it has a single value (RWF) and determines nothing else.

Final tables with real rows:

**PROVINCE**

| province_id | province_name |
|---|---|
| 1 | Eastern Province |
| 2 | Kigali City |
| 3 | Northern Province |
| 4 | Southern Province |
| 5 | Western Province |

**DISTRICT** (3 of 29 rows)

| district_id | district_name | province_id (FK) |
|---|---|---|
| 9 | Nyarugenge | 2 |
| 12 | Gicumbi | 3 |
| 22 | Administrative unit not available | 5 |

**MARKET** (3 of 109 rows)

| market_id | market_name | district_id (FK) | latitude | longitude |
|---|---|---|---|---|
| 1076 | Kigali | 9 | -1.95 | 30.06 |
| 1063 | Gisenyi | 22 | -1.7 | 29.26 |
| 2355 | Gihembe (Camp) | 12 | -1.6 | 30.08 |

**CATEGORY** (4 of 8 rows)

| category_id | category_name |
|---|---|
| 1 | cereals and tubers |
| 2 | meat, fish and eggs |
| 3 | milk and dairy |
| 4 | miscellaneous food |

**UNIT**

| unit_id | unit_code |
|---|---|
| 1 | KG |
| 2 | L |
| 3 | Sack |
| 4 | Unit |

**COMMODITY** (4 of 65 rows)

| commodity_id | commodity_name | category_id (FK) | unit_id (FK) |
|---|---|---|---|
| 51 | Maize | 1 | 1 |
| 50 | Beans | 7 | 1 |
| 68 | Cassava | 1 | 1 |
| 76 | Maize flour | 1 | 1 |

**PRICE_TYPE**

| price_type_id | price_type_name |
|---|---|
| 1 | Retail |
| 2 | Wholesale |

**PRICE_FLAG**

| flag_id | flag_code |
|---|---|
| 1 | actual |
| 2 | aggregate |

**PRICE_RECORD** (5 of 157,793 rows)

| price_id | price_date | market_id (FK) | commodity_id (FK) | price_type_id (FK) | currency_code | price | usd_price |
|---|---|---|---|---|---|---|---|
| 1 | 2000-01-15 | 1076 | 51 | 2 | RWF | 206.11 | 0.6 |
| 2 | 2000-01-15 | 1076 | 50 | 2 | RWF | 108.02 | 0.32 |
| 3 | 2008-01-15 | 1063 | 68 | 1 | RWF | 210 | 0.39 |
| 4 | 2020-06-15 | 2355 | 51 | 1 | RWF | 303.57 | 0.32 |
| 5 | 2020-06-15 | 2355 | 76 | 1 | RWF | 546.92 | 0.58 |

**PRICE_RECORD_FLAG** (junction)

| price_id (FK) | flag_id (FK) |
|---|---|
| 4 | 1 |
| 4 | 2 |
| 5 | 1 |
| 5 | 2 |
| 3 | 1 |

**PRICE_ALERT** and **AUDIT_LOG** have no rows yet; they are filled by the PL/SQL triggers and procedures built in Phase IV.

## 6. Field mapping and cleaning checklist (Task 5)
Every raw field is used; none is dropped. "Conversion" lists what Phase IV must do when loading.

| Raw field | Target table.column | Conversion / cleaning note |
|---|---|---|
| date | PRICE_RECORD.price_date | text `yyyy-mm-dd` → DATE |
| admin1 | PROVINCE.province_name | take distinct values (5) |
| admin2 | DISTRICT.district_name | take distinct values (29); decide what to do with the placeholder `Administrative unit not available` (1 market, 2,246 rows) |
| market | MARKET.market_name | trim spaces |
| market_id | MARKET.market_id (also PRICE_RECORD.market_id) | text → NUMBER |
| latitude | MARKET.latitude | text → NUMBER (negative values are correct) |
| longitude | MARKET.longitude | text → NUMBER; note 6 coordinate pairs are shared by 14 markets |
| category | CATEGORY.category_name | distinct values (8) |
| commodity | COMMODITY.commodity_name | review inconsistent capitalisation and overlapping names (dataset card, checks 10–11) |
| commodity_id | COMMODITY.commodity_id (also PRICE_RECORD.commodity_id) | text → NUMBER |
| unit | UNIT.unit_code | distinct values (4) |
| priceflag | PRICE_FLAG.flag_code + PRICE_RECORD_FLAG rows | **split on comma**: `actual,aggregate` → 2 junction rows (6,520 rows affected) |
| pricetype | PRICE_TYPE.price_type_name | distinct values (2) |
| currency | PRICE_RECORD.currency_code | one value (RWF) |
| price | PRICE_RECORD.price | text → NUMBER (decimal point `.`) |
| usdprice | PRICE_RECORD.usd_price | text → NUMBER |
| *(generated)* | PRICE_RECORD.price_id, lookup IDs | sequences / identity columns in Oracle |

## 7. Class demo – where one record ends up (Task: 5-minute demo)
Raw record (line 148107 of the file): `2020-06-15, Northern Province, Gicumbi, Gihembe (Camp), 2355, -1.6, 30.08, cereals and tubers, Maize, 51, KG, actual,aggregate, Retail, RWF, 303.57, 0.32`

| Raw value | Ends up in |
|---|---|
| 2020-06-15 | PRICE_RECORD.price_date |
| Northern Province | PROVINCE.province_name |
| Gicumbi | DISTRICT.district_name (linked to its province by `province_id`) |
| Gihembe (Camp) / 2355 | MARKET.market_name / MARKET.market_id (linked to its district by `district_id`) |
| -1.6, 30.08 | MARKET.latitude, MARKET.longitude |
| cereals and tubers | CATEGORY.category_name |
| Maize / 51 | COMMODITY.commodity_name / commodity_id (linked to category and unit) |
| KG | UNIT.unit_code |
| actual,aggregate | two rows in PRICE_RECORD_FLAG → PRICE_FLAG `actual` and `aggregate` |
| Retail | PRICE_TYPE.price_type_name |
| RWF | PRICE_RECORD.currency_code |
| 303.57 | PRICE_RECORD.price |
| 0.32 | PRICE_RECORD.usd_price |
