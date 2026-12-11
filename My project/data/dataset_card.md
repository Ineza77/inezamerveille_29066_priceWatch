# Dataset Card – WFP Food Prices for Rwanda

|Item|Value|
|-|-|
|Project|PriceWatch Rwanda – Market Food Price Monitoring and Price Spike Alert System|
|Raw file|`data/raw/wfp\_food\_prices\_rwa.csv` (kept exactly as downloaded, never edited)|
|Source|World Food Programme (WFP), published on the Humanitarian Data Exchange (HDX)|
|Source link|https://data.humdata.org/dataset/wfp-food-prices-for-rwanda (resource: "Rwanda - Food Prices", CSV)|
|Licence|Creative Commons Attribution for Intergovernmental Organisations (CC BY-IGO)|
|Format|CSV, comma-separated, 1 header row, Windows (CRLF) line endings, all values read as text|
|Size|20,630,005 bytes (about 19.7 MiB); 157,793 data rows; 16 columns|
|Time covered|2000-01-15 to 2026-08-15 (295 monthly dates)|
|Date collected|2026-11-27|
|Personal data|None. The file holds market names, commodity names and prices only (no names of people, phone numbers or ID numbers), so no anonymisation was needed.|
|File fingerprint (MD5)|`a189fef96b86381fc2b5215fd8949bda` – lets anyone check that the raw file was not changed|

## What one record represents

One row is **one price observation**: the price of one commodity, in one unit, in one market, for one month, for one price type (Retail or Wholesale), with its value in Rwandan francs (RWF) and in US dollars.

## Columns (16)

`date, admin1, admin2, market, market\_id, latitude, longitude, category, commodity, commodity\_id, unit, priceflag, pricetype, currency, price, usdprice`

## Data quality report (counts only – nothing has been fixed; cleaning is Phase IV)

Checked on all 157,793 rows.

|#|Check|Result|
|-|-|-|
|1|Total records|157,793 (requirement: at least 500)|
|2|Missing / empty values|0 in every one of the 16 columns|
|3|Fully duplicated rows|0|
|4|Duplicates on the natural key (date, market, commodity, price type)|0|
|5|Dates stored as text (ISO `yyyy-mm-dd`)|157,793 rows; 0 invalid; all 157,793 dates fall on the 15th of a month|
|6|Numbers stored as text (price, usdprice, latitude, longitude, market\_id, commodity\_id)|all 157,793 rows – the whole CSV is read as text|
|7|Placeholder text in a location column: `Administrative unit not available` in `admin2`|2,246 rows, all from 1 market (Gisenyi, Western Province)|
|8|Several values packed in one cell: `priceflag` = `actual,aggregate`|6,520 rows (4.1%); the other values are `actual` (148,105) and `aggregate` (3,168)|
|9|Different markets sharing identical coordinates|6 latitude/longitude pairs are used by 14 different markets, so coordinates are approximate|
|10|Inconsistent capitalisation inside commodity names|`Livestock (Goat)` and `Livestock (Sheep)` (3,587 rows) vs `Livestock (cattle)`, `Livestock (hen)`, `Livestock (pig)` and `Meat (goat)`|
|11|Overlapping commodity names for similar products|Beans: 4 names; Rice: 6 names; Potatoes: 2 names – to be reviewed in Phase IV|
|12|`usdprice` cannot be recomputed exactly from `price`|the implied exchange rate (price ÷ usdprice) varies by more than 1% within the same month on 266 of 295 dates, because usdprice is rounded|
|13|Uneven coverage over time|162 rows for 2000–2007, 27,275 rows for 2015 but only 610 rows for 2016|
|14|Very small groups|`Wholesale` price type: 669 rows; `Sack` unit: 2,799 rows (charcoal only); `currency` has a single value (RWF)|
|15|Spelling variants of the same district, province, market or unit (case or spaces)|0 found|
|16|Latitude values below zero|all 157,793 rows – this is correct for Rwanda (southern hemisphere), not an error|

## Distinct values (for the design)

Provinces (5), districts (29 including the placeholder), markets (109), categories (8), commodities (65), units (4), price types (2), flags (2 after splitting `priceflag`), currencies (1).

