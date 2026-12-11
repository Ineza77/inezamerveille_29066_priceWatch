# inezamerveille_29066_priceWatch
# PriceWatch Rwanda: Market Food Price Monitoring and Price-Spike Alert System

**Student:** INEZA RUTAYISIRE Merveille  
**Student ID:** 29066  
**Course:** INSY 8311, Database Development with PL/SQL  
**Instructor:** Eric Maniraguha  
**Institution:** Adventist University of Central Africa (AUCA), Faculty of Information Technology  
**Academic year:** 2026-2027 

---

## 1. Problem Statement

Food prices in Rwandan markets can change quickly, and households, traders and planners are often affected before anyone notices. Price records come from different reports and files, so there is no single place where prices by market, district and commodity can be compared over time. As a result, sudden rises in staples such as maize, beans and potatoes are found late, and nobody records who was alerted or what was done.

## 2. Proposed Solution

PriceWatch is an Oracle PL/SQL database that stores real market price records by district, market and commodity. PL/SQL code compares each new price with the commodity's recent average and opens an alert when the rise passes a set percentage. Triggers reject invalid prices and keep an audit log of every change, and a scheduled job scans for spikes automatically every night.

## 3. Objectives

**Main objective:** Build an Oracle PL/SQL database that monitors Rwandan market food prices and raises alerts when prices rise abnormally.

**Specific objectives:**
1. Store real WFP market price data in a normalized (3NF) Oracle database.
2. Calculate average prices and percentage changes per commodity, market and period using PL/SQL functions.
3. Detect price spikes automatically and record each alert from opened to closed.
4. Enforce data quality and security with triggers, a restriction rule and an audit log.
5. Run a nightly scheduled job that scans new prices and creates alerts without manual work.

## 4. Data Source

| Item | Detail |
|---|---|
| Dataset | Rwanda - Food Prices |
| Publisher | World Food Programme (WFP), via the Humanitarian Data Exchange (HDX) |
| Link | https://data.humdata.org/dataset/wfp-food-prices-for-rwanda |
| Content | Market-level food prices for Rwanda (market, commodity, date, price) |
| Size | THOUSANDS OF RECORDS: confirm the exact row count after download |
| Licence | CONFIRM ON THE HDX PAGE before submitting (must allow educational use) |
| Personal data | None: records are market-level prices, not individuals |

The raw CSV is stored in the `data/` folder.

## 5. Innovation

**Option:** Smart automation (the database acts on its own on a schedule)  
**Tool:** `DBMS_SCHEDULER`

A nightly scheduled job runs the spike-detection procedure on newly loaded prices, opens alerts for commodities whose price has risen sharply, and lists open alerts for managers. All business rules stay in PL/SQL. The job is demonstrated live in the final presentation and documented in the `innovation/` folder.

## 6. Planned Tables (3NF)

| Table | Purpose | Key columns |
|---|---|---|
| `DISTRICT` | Districts and provinces | district_id (PK), district_name, province |
| `MARKET` | Markets in each district | market_id (PK), market_name, district_id (FK) |
| `COMMODITY_CATEGORY` | Food groups (cereals, tubers, pulses...) | category_id (PK), category_name |
| `COMMODITY` | Food items and units | commodity_id (PK), commodity_name, unit, category_id (FK) |
| `PRICE_RECORD` | Each observed price | price_id (PK), market_id (FK), commodity_id (FK), price_date, price_type, price_rwf |
| `ALERT_RULE` | Spike thresholds per commodity | rule_id (PK), commodity_id (FK), threshold_pct, window_months |
| `PRICE_ALERT` | Spike alerts and their status | alert_id (PK), price_id (FK), rule_id (FK), avg_price, pct_change, status, created_at, closed_at |
| `AUDIT_LOG` | Record of every data change | log_id (PK), table_name, action, old_value, new_value, changed_by, changed_at |

**Relationships:** a district has many markets; a market has many price records; a commodity belongs to one category and has many price records; a price record may trigger one alert under one alert rule.

## 7. Planned PL/SQL Features

| Feature | Where it is used |
|---|---|
| **Function** `get_avg_price` | Returns a commodity's average price in a market over the last N months |
| **Function** `calc_pct_change` | Returns how far a new price is above or below that average |
| **Procedure** `record_price` | Validates and inserts a new price record |
| **Procedure** `detect_spikes` | Loops through new prices and opens alerts when the change passes the rule threshold |
| **Procedure** `close_alert` | Closes an alert with a resolution note |
| **Cursor** | Used inside `detect_spikes` to scan new prices commodity by commodity |
| **Package** `pkg_price_watch` | Groups the functions and procedures above |
| **Trigger** (validation) | Rejects zero or negative prices and duplicate market/commodity/date records |
| **Trigger** (audit) | Writes every insert, update and delete on price data to `AUDIT_LOG` |
| **Restriction rule** | Blocks changes to price data on weekends and public holidays |
| **Exceptions** | `e_invalid_price`, `e_duplicate_record`, `e_alert_already_closed` give clear error messages |
| **Scheduler job** | `nightly_spike_scan` runs `detect_spikes` every night |

## 8. Repository Structure

```
docs/
  research/       research_log.md
  proposal/       2-page proposal
  presentation/   Phase 0 slides
data/             raw dataset
innovation/       added in the final phase
```

Later phases add business process diagrams, ERD, data dictionary, SQL scripts and screenshots.

## 9. References

World Food Programme. (n.d.). *Rwanda - Food prices* [Data set]. Humanitarian Data Exchange. https://data.humdata.org/dataset/wfp-food-prices-for-rwanda






## Phase I – Business Process Modeling

### Selected business process
**Price Spike Detection and Alert Handling** in PriceWatch Rwanda: from the release of new WFP market price data, through validation and automatic spike detection in Oracle PL/SQL, to the analyst's review and the manager's decision on whether to act.

- **Purpose:** detect sudden rises in staple food prices in Rwandan markets early, and make sure each alert is reviewed and answered.
- **Objectives:** keep only valid price records; compare each new price with its recent average; open an alert when the price is more than 120% of the previous 3-month average; track every alert from OPEN to CLOSED.
- **Expected outcome:** a validated price history, a traceable list of alerts with their cause and decision, and a dashboard for decision makers.
- **Problem addressed:** price records are scattered, so sharp increases go unnoticed and nobody records who responded.
- **Why it matters:** early detection lets authorities and partners react before households are hurt by high food prices.

### Modeling tool
**draw.io (diagrams.net)**

### Published diagram link
https://viewer.diagrams.net/?tags=%7B%7D&lightbox=1&viewer-ui=classic&highlight=0000ff&edit=_blank&layers=1&nav=1&title=business_process_diagram.drawio&dark=auto#R7Z1pc9o4GIB/DTPth93xgTk+EiBsZ2iTBbrdfuoIWwZtbIuRRUj661eHZWzspMYbVgZCOwHr8KH38XvosFv2MHzyUQBb9rhlDFqWwf/bQw+BFQEh20Beyx61LGtDkAt3gLrr32IUblgNy2LZEQihLHDPC7CU+QY98O8RpNClCEfs9wdZ5SOvkz2QOlz4NCFgs/6MPRiwFO9J7rJrduVRvGeZYPd6MmFF1HmZ+4Q5+pmci2kkqVvkwThXkGIcULTJJ7o4itjJ5tIAIXiXL+bjIH/UDVjBQsLcBUEx9Rvy6FqmWl3D2Gf8AdFqrQ5tOklOCFTpJCFeAw/vMknFdlStSTCmL2bvm3wIgyAj4OQ4Lev2+LrpdRIY0f++O4qo4iu7y+QoMX1W7UvhE8u7WdMwYAkm++njiCYc8H3L7aSCyh/iABOxA9sQH5YOArSKWFoAfb7HR0goYnIcJMkh8jy+jxt5Co8g2Gax/8bvC5Y+24HIA/yqxlarZ7T6Nvv92o3BirO/g4Adjn3/wTYDFK3SOwb5CHofk2OyMvAp0xKvN2vm1oI4hJQ8s+11hrV2IqHdHkwzBfMpXya5/ZRQQXJbrNI9VxU1K5NI+2goAhDBEs6KUMQ7FPLCHAxM0E8mccDx4GLerRGF8w1wedkd0zl5emIKiMKnbeRxMq0jcGIqNcik+w7/xw+QnNvtQb74iBMg+AFmcjriUwbeCFBO2p3vM7zIaRgx7SIkltN5FZKebkisM4UEAt/0l28LSU47zZ9jCrlN/3BHgMs1rHE/ZY09/3N6Ih1j1+AnNd7aALLPFKBTaJnPgDxAmrFigwgEjKPT8FJmlH7Fi9PWzUv7THk5hcK5xZh7NHPobgmiXL6fQcS83FMZKOd4YLpaLdS8CiysCgtRYB6DMkqUnzoFSxjc4xgJv9IeLTGlOCxxZCneHABkVAfGc2DPa5cB0bOWtgBC5qhgxypDZM5xbtm81SK4Y3+/3d7zFkkUjCf9GvAIUACWKg74H7zfdp6aFK0EG9NyNGKzqOT6EryNPOi9Akx5qPQqBIC4OWVzNBMFAqYYeKn0ldxFLwS74IhicVFgJSMhKiHoBDwuWzI90llRsdMkJU1wboYtZ8SVz2Iw+fRl8uN+9mk4VuVY2++LngSpXhEpFlDlmLL6Tp4pQytTlTxlHUwB2PPdUsPj9uDSL2PqLxbBM9XBEYJAuLuEd5cMMoTtxc/D3KGsjziJofJyZDzu4jDEnjBfVbCbSewI9CFrSHEoAW3cKPYcI8+e1ddpBifV9Nkah8tt/HbcHXrMvm+5paB5nWXHKVVeM7xLybFv/z9xmnlxdttNEueiUsx0JuZpBv/hncFSgyidEGBujCAhmBxljAZfR58WP6Z3k0Ypg66Zp6dt6aRnXEkZNMUpzru47RKt0nNhuVZZ9py2Y5QxN2aQCWMlmSMCQXaraHJ++0qbKD60BtmLShH2mWiXOcUEtva+R+KdHKFShF/7YzYe3s1GjdIqfatRNslpKjU13NshDvl1iPan3LsFTL589NEysC8ogo8IM1fJMviYU8hObB0f5b42lirTtJuE1aRa1NRAz/W+GAeZfMtRECmmTuXW9kuEbR8I2+4cCLunM0QeVxL2dXgmEe+XAXKoWlOXXFsFQc1wSzpNNTA13JIhgbL3JJGw8SGmgAqDcnc//vKxhocymI5ni2aZEsdpkilZdJsKUA0PZcYcENGhqwCScbPqfFujmDm+x/Wo5TAatprsoxyClY5B6fFRqnXHNNBHmcBoiyIOTCymS2nsYTO7/SbJdNFrqLLwfdh5Qczd/tIodSqGAY6zxgZwO3M7mM7H7HswHcw+V1MUXxtub7oH3mynqxOhcSW1cB3erA+ChEBA+JwolxOprb/N7FhGHhS9jkn/knQNjnwkZCxNivAkgMedExdsJQTCVSGQD/zByANydi4vB2PGr3CML0Ed9buNsmjK4F4EZiPoIg8KjOINjuIENA4V4XR5LD9OuXLzBvAC4LLMXh6unql3wkxTZ8zUMVsD4q7RYwpMnDFYhs9HJA38yOfYGVa7te/9ZTG8u4beNhDl/sHLilH86MxI0xvFjyuNTl2HV6X8eaYDcfAosJO2FUiAtTlYVluZOrWUTOs0c7WSBXqFBWRFiPCWuGrwsMgV24Oa+4sJXeMVjkAw3qfe7FWckaePeToDImZJjZYBdh9kEp8E3FITjw8IkJ8XaFNnYRXpM4HjLzlrAYf6BrgPK3FWZZON4ROif6szZL+/8xP/3Um2Rk/JdYiNZ7URMcH9nd3I1OKb+2piS9WTrUkBWUGqzEYB7pp8Esj8Rq6zs7LUA5tVD7ZFiRa7VNr2hH3PsHdy2qwCbfnpsOdOnl2TPOt6yNOj5yaXqOfa9WibvOu5X9C2B+x7jq/Kes4u0PYFnz9vTk3tZl8Pb3q02/gStVvnXbs1kzY1PTVD23e++OPcgevWVG/td+BODJxzgeqtV5M2552209KmJrxmaLN/E13Mrcw05HPHr1/Tul5RpKondhgX8buE2EF1P78D1zR9p6b1HrhzYnwjmUFw9vDVHH5QTXMN8GnqKekW4FNjah6kAAUXEFeYdccjutdDnyZXr9hPdwG41RyEmFxRN50mZde7TNeu5jiEao6rAK6OfjP/q34bX6R+qzkMcU36TVMk0S+NJM6fuJpDEao9roE4TRNKVLdCBrlkCrt84DSBGywX8J45gnUHJ1QDXR+DRkUG816dWYPB4uhrOlk5XT9+5vjVHa1QbXMN+Gka+y+Oxp49b8HqB32Zr1++D+Hg0cCHjw6u8D6EQpNO4Qryid0i+c2fAi33m10C8PqLCfrqWa2apGNUEc5Jlpq85ZMf5PNY0wVL6eMcTiFju0TG3ddlrPfFAit9y4ne5OEMlCD4CJOGEm+8ibcBlWKe6RSzZTdLzlZT5FxnEeLXTfIM3Oxd/FXrXWw1S7z6HlT6BuusRjCAdH8Tg3RVYLpoT5OUO6YGKYsyL7zsKqmfea1YtozIVe84kxlJhf270P4F (File → Publish → Link, tested in an incognito window)

Short link (redirects to the same diagram): https://tinyurl.com/2wph99wc

### Supporting documents
- Diagram (PDF): [docs/business_process/business_process_diagram.pdf](docs/business_process/business_process_diagram.pdf)
- One-page explanation: [docs/business_process/business_process_explanation.pdf](docs/business_process/business_process_explanation.pdf)

### Actors and responsibilities
| Actor | Type | Responsibility |
|---|---|---|
| WFP / HDX | External source | Publishes monthly market food price data (CSV). |
| Data Officer | Employee / user | Downloads the price file and loads it into the staging table. |
| PriceWatch System (Oracle PL/SQL) | System | Validates rows, stores prices, computes the 3-month average, creates alerts, writes the audit log, archives old alerts. |
| Power BI Dashboard | System | Displays price trends and alerts from the Oracle database. |
| Market Price Analyst | Employee / user | Reviews alerts and price history, classifies them as genuine or false alarm, records cause and recommendation. |
| Food Security Manager | Decision maker / external stakeholder | Reads the escalated alert, decides on the response, records it and closes the alert. |

### Data-generating activities
| # | Activity | Actor | Operation | Table(s) | Information generated or used |
|---|---|---|---|---|---|
| 1 | Load rows into staging table | Data Officer | **Create** | STAGING_PRICE | Raw date, district, market, commodity, unit, price |
| 2 | Validate each row | System | **Retrieve** | DISTRICT, MARKET, COMMODITY, PRICE_RECORD | Reference data used to check validity and duplicates |
| 3 | Reject row and log error | System | **Create** | AUDIT_LOG | Rejected row, error reason, timestamp |
| 4 | Store valid price | System | **Create** | PRICE_RECORD | Date, market, commodity, unit, price |
| 5 | Compare with 3-month average | System | **Retrieve** | PRICE_RECORD | Previous prices for the same district and commodity |
| 6 | Create alert (OPEN) | System | **Create** | PRICE_ALERT | Alert id, price, average, % rise, status OPEN, date |
| 7 | Review alert and history | Analyst | **Retrieve** | PRICE_ALERT, PRICE_RECORD | Alert details and 12-month price history |
| 8 | Close as false alarm | Analyst | **Update** | PRICE_ALERT | Status FALSE ALARM, comment |
| 9 | Confirm spike and escalate | Analyst | **Update** | PRICE_ALERT | Status CONFIRMED, cause, recommendation |
| 10 | Decide response, record decision, close alert | Manager | **Update** | PRICE_ALERT | Decision, action taken, status CLOSED |
| 11 | Archive old closed alerts | System (scheduled job) | **Delete / archive** | PRICE_ALERT | Alerts closed for over 24 months moved out of the active table |





## Phase II – Data Sourcing, Normalization and Logical Design

### Dataset
- **Source:** WFP Food Prices for Rwanda, published on the Humanitarian Data Exchange (HDX): https://data.humdata.org/dataset/wfp-food-prices-for-rwanda
- **Raw file:** [data/raw/wfp_food_prices_rwa.csv](data/raw/wfp_food_prices_rwa.csv) – kept exactly as downloaded (never edited)
- **Size:** 157,793 records, 16 columns, January 2000 to August 2026
- **One record:** the price of one commodity in one market for one month and one price type (Retail or Wholesale)
- **Personal data:** none (markets, commodities and prices only), so no anonymisation was needed
- **Dataset card (source, licence, format, size, date collected, quality report with counts):** [data/dataset_card.md](data/dataset_card.md)

### Design documents
| Deliverable | File |
|---|---|
| Normalization (UNF → 1NF → 2NF → 3NF with real rows, field mapping, class demo) | [docs/design/normalization.md](docs/design/normalization.md) |
| Logical ERD (crow's-foot notation) | [docs/design/erd.png](docs/design/erd.png) |
| Data dictionary (columns, keys, required/unique, relationships) | [docs/design/data_dictionary.md](docs/design/data_dictionary.md) |

### Summary of the design
- **12 tables in 3NF:** PROVINCE, DISTRICT, MARKET, CATEGORY, UNIT, COMMODITY, PRICE_TYPE, PRICE_FLAG, PRICE_RECORD, PRICE_RECORD_FLAG (junction table), plus the system tables PRICE_ALERT and AUDIT_LOG from Phase I.
- **Normalization steps:** 1NF removed the repeating group in `priceflag`; 2NF removed partial dependencies on market and commodity; 3NF removed transitive dependencies (district → province, commodity → category and unit).
- **Data quality (counts only, nothing fixed yet):** 0 missing values and 0 duplicates, but dates and numbers are stored as text, 6,520 rows have two values in `priceflag`, and 2,246 rows have the placeholder district `Administrative unit not available`. Cleaning is done in Phase IV.

