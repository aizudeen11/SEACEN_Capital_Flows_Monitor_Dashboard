# cfm_data — SEACEN Capital Flow Monitor data pipeline

`cfm_data.py` builds every table the SEACEN Capital Flow Monitor dashboard needs. It reads two Excel workbooks and several public data sources (APIs and downloads). `data_section_2.py` builds the Section 2 balance of payments (BoP) and international investment position (IIP) tables. `data download.py` uploads all of them to Google Sheets.

## Contents

- [Quick start](#quick-start)
- [Uploading to Google Sheets](#uploading-to-google-sheets)
- [Inputs](#inputs)
- [Functions and outputs](#functions-and-outputs)
- [Settings to update](#settings-to-update)
- [Things that can crash it](#things-that-can-crash-it)
- [Things that give wrong numbers without an error](#things-that-give-wrong-numbers-without-an-error)
- [Method notes and open questions](#method-notes-and-open-questions)

## Quick start

**Python environment.** Python 3.11 or later. Use the same virtual environment as the app (see the main README's Quick start) and install the pipeline's packages into it:

```bash
pip install -r cfm_data/requirements.txt
```

These include `pandas`, `numpy`, `requests`, `openpyxl`, `arch` (for the FSI's GARCH step) and the Google Sheets packages used for uploading.

From the project folder, with the environment active:

```bash
# Build everything and print a summary (uses the workbooks in cfm_data/)
python cfm_data/cfm_data.py

# Use workbooks saved elsewhere
python cfm_data/cfm_data.py --raw "path/to/raw data for CFM.xlsx" --fsi "path/to/00 dlx.xlsx"

# Override the automatic FSI cutoff
python cfm_data/cfm_data.py --cutoff YYYY-MM
```

**From other code** (e.g. `processed_data.py`), import the module and use the functions:

```python
from cfm_data.cfm_data import load_all, gdp_growth, cpi_inflation

tables = load_all()             # dict of every table, see below
yoy, yoy_3mma, gaps = cpi_inflation()
```

A full `load_all()` takes about a minute. Most of the time goes on the downloads and the FSI's rolling-beta loop.

## Uploading to Google Sheets

`data download.py` builds the tables with `cfm_data.py` and `data_section_2.py` and writes them to three Google Sheets: main, FSI and Section 2.

**What the dashboard reads:** `processed_data.py` downloads the *published* copies of both Google Sheets (main and FSI) and caches them for a day. So after an upload, every chart updates on the next app start once its cached copy has expired (see [Upload problems](#upload-problems)). The local `test (1).xlsx` is used only if the main sheet can't be downloaded.

### One-time setup

1. **Packages:** everything both scripts need is listed in `cfm_data/requirements.txt` (see [Quick start](#quick-start)).
2. **Service-account key:** create a Google Cloud service account with the Google Sheets API enabled, download its JSON key, and put it in `cfm_data/` as `credential.json`. To use another name or location, set `GOOGLE_CREDENTIALS_FILE` in `.env`.
3. **Sheet access:** share both Google Sheets with the service account's email address (the `client_email` in the key file), with **Editor** access.
4. **Settings:** copy `cfm_data/.env.example` to `cfm_data/.env` and fill in:
   - the key-file path;
   - the three sheet IDs (`SHEET_ID_MAIN`, `SHEET_ID_FSI`, `SHEET_ID_SECTION2`: the long ID in each sheet's URL);
   - the two Section 2 source paths (`DATA`, `AUTOMATION`), and optionally `IIPBOP`; see [Section 2 inputs](#section-2-inputs).
5. **Publish the sheets:** in each Google Sheet, **File → Share → Publish to web** the whole document as Microsoft Excel (.xlsx), with **Automatically republish when changes are made** ticked. The dashboard reads these published links (`MAIN_URL` and `FSI_URL` in `processed_data.py`).

`.env` and any `credential*.json` file are listed in the project's `.gitignore`, so they're never committed. Only `.env.example` (no real values) is meant to be shared.

### Running it

```bash
cd cfm_data
python "data download.py" --dry-run                  # build everything, upload nothing, show what would go where
python "data download.py"                            # build and upload everything
python "data download.py" --only fx cds fsi          # upload only these worksheets
python "data download.py" --xlsx backup.xlsx         # also save every table to a local Excel file
python "data download.py" --cutoff YYYY-MM           # override the automatic FSI cutoff
python "data download.py" --section2-year 2019       # first year of the Section 2 tables (default 2019)
python "data download.py" --only quarterly_type_half quarterly_type_quarter quarterly_region_half annual_type_full annual_region_full iip_missing cb_filled
                                                     # Section 2 only
```

A full run builds every table, Section 2 included, so it needs the Section 2 source files. To refresh only the dashboard's data, list its worksheets with `--only`.

### What goes where

| Sheet (`.env`) | Worksheets |
|---|---|
| `SHEET_ID_MAIN` | `vix_data`, `policy_rate1`, `fx`, `cds`, `liquidity`, `gdp_growth`, `stock_price_index`, `sovereign_bond_yields`, `capital_flows`, `inflation_forecast`, `gdp_growth_forecast`, `cpi_yoy`, `cpi_yoy_3mma`, `today` (upload log, see below) |
| `SHEET_ID_FSI` | `fsi`, `yield_data_calc`, `stock_data_calc2`, `empi`, `financial_sector_beta`, `garch`, `fsi_missing` |
| `SHEET_ID_SECTION2` | `quarterly_type_half`, `quarterly_type_quarter`, `quarterly_region_half`, `annual_type_full`, `annual_region_full`, `iip_missing`, `cb_filled`, `today` (its own upload log) |

The worksheet names in `SHEET_ID_MAIN` are the ones `processed_data.py` reads. **Don't rename them** without changing the app too. The app builds its two policy-rate subsets from `policy_rate1`, so only the full table is uploaded. The Section 2 worksheet names are read by the dashboard's Capital Flows tab (`processed_data.dfs2()`) and by other applications, so keep those too, along with their column layout and names (the dashboard renames economies for its charts itself).

The main sheet also holds two worksheets you maintain by hand, which the uploader never touches: `economics_event` (the event markers) and `to_show` (the display switches; see the main README).

### How uploading behaves

- **Build first:** every requested table is built before anything is uploaded, so a data error stops the run before Google Sheets is touched.
- **Existing worksheets are overwritten in place, then trimmed.** The new table is written over the old one, every cell included, so nothing old survives inside it. Then any leftover rows and columns are cut off.
  - A worksheet's link, its position and any formulas pointing at it keep working.
  - Nothing is cleared first, so a failed request leaves that worksheet's **old data in place**, never an empty worksheet.
  - A worksheet that doesn't exist yet is created.
- **Other worksheets:** worksheets the script doesn't manage (e.g. `economics_event`) are never touched.
- **How values are written:**
  - Dates are written as `YYYY-MM-DD`, so Sheets stores them as real dates.
  - Wide tables get their row labels as the first column, and month headers as `YYYY-MM`.
  - Missing values become empty cells.
- **Pacing:** Google allows 60 requests per minute per user. The script counts its requests and pauses ("pausing …s to stay under Google's 50-per-minute limit") once 50 have gone out in the last minute, to leave headroom. A full upload therefore takes a couple of minutes. The limit is `REQUESTS_PER_MINUTE`.
- **Retries:** if Google still answers "too many requests" (HTTP 429) or with a server error, the script waits 65 seconds (long enough for Google's one-minute window to reset) and retries, up to 3 times.
- **If a run stops partway:** worksheets not yet updated keep their previous data. The script lists the ones it finished and prints the exact `--only …` command to upload the rest.
- **Upload log (`today` worksheet):** every run rewrites it with one row per table: `Table`, `Spreadsheet` (main, FSI or Section 2), `Rows`, `Columns`, `Covers to` (latest period) and `Last updated`.
  - The main sheet's log covers the main and FSI tables. The Section 2 sheet has its own `today` log, so a Section 2 upload doesn't change the dashboard's refresh date.
  - With `--only`, the rows of tables not uploaded keep their previous values. The uploaded rows get a new `Last updated`, so the sidebar's refresh time moves even if only one table changed.
  - It's written as plain text, so Sheets doesn't turn "Aug 2026" into a date.
  - The dashboard reads it for the sidebar's **Data last refreshed** time and for the sizes in its **Data pipeline** tab.
  - The `fsi` row's `Covers to` is the FSI cutoff that was used.

### Upload problems

| Message | Cause | Fix |
|---|---|---|
| `SHEET_ID_MAIN is not set` | `.env` is missing or the value is empty | Fill it in `cfm_data/.env` |
| `Service-account key file not found` | No `credential.json` in `cfm_data/` | Copy the key file there, or point `GOOGLE_CREDENTIALS_FILE` at it |
| `Section 2: DATA not set in …` (or `AUTOMATION`) | A Section 2 source path is missing from `.env` | Add it to `cfm_data/.env` (names as in `.env.example`), or leave Section 2 out with `--only` |
| `Section 2: the path in … doesn't exist` | A Section 2 path in `.env` is wrong, the `BOP & IIP data` folder is missing, or a file or folder was moved | Correct the path in `cfm_data/.env`, or put the workbooks back in `cfm_data/BOP & IIP data/` |
| `Section 2: no SEACEN economy sheets found in …` | A workbook's sheets aren't named like `Korea (KR)`, or the names don't match `SEACEN_ECONOMIES` | Rename the sheets, or update `SEACEN_ECONOMIES` in `data_section_2.py` |
| `FileNotFoundError: … IMF BOP Quarterly.xlsx` (or another workbook) | A compiled workbook is missing or renamed | Restore it in `BOP & IIP data` with its original name |
| `APIError: [403] The caller does not have permission` | The sheet isn't shared with the service account | Share it with the key's `client_email` as Editor |
| `APIError: [404] Requested entity was not found` | Wrong sheet ID | Copy the ID from the sheet's URL |
| `APIError: [429]` after all retries | Something else is using the same Google account's quota at the same time (pacing normally prevents this) | Wait a minute, then run the `--only …` command the script printed |
| Dashboard still shows old data | The app downloads the *published* sheets and caches them for a day in the project's `.cache/` folder; it also reads them only when it starts. Google also takes a few minutes to update a published sheet after an upload | Wait about 5 minutes after the upload, then restart the app. **Live app:** on shinyapps.io, **Applications → (the app) → Restart**; if it still shows old data, redeploy with an empty `.cache/` or wait a day. **Locally:** delete the files in `.cache/` and restart the app |
| Dashboard shows "unknown" refresh date | The main sheet couldn't be downloaded, so the app fell back to `test (1).xlsx` | Check the internet connection and that the main sheet is still published to the web |

## Inputs

### Workbooks

Both workbooks sit in `cfm_data/`, next to `cfm_data.py`. The default paths are found relative to that file, so no user-specific path is hardcoded and the folder can be moved as a whole.

```
cfm_data/
├── cfm_data.py
├── data_section_2.py       # builds the Section 2 BoP / IIP tables
├── data download.py        # uploads the tables to Google Sheets
├── .env                    # private settings (git-ignored)
├── .env.example            # template for .env
├── credential.json         # Google service-account key (git-ignored, add yourself)
├── README.md
├── raw data for CFM.xlsx   # RAW_PATH
├── 00 dlx.xlsx             # FSI_PATH
└── BOP & IIP data/         # Section 2 workbooks (see Section 2 inputs below)
```

| Constant | File | Sheets used |
|---|---|---|
| `RAW_PATH` | `raw data for CFM.xlsx` | `GDP`, `Policy Rate`, `FX`, `CDS`, `Yields YTD`, `stock indices`, `Inflation forecast`, `GDP growth`, `Inflation`, `VN CPI` |
| `FSI_PATH` | `00 dlx.xlsx` | `00 dlx` (first sheet), `Yields2`, `Stock Price Indexes`, `FX`, `ORA` |

The `Metadata` sheet in `raw data for CFM.xlsx` isn't read. Every sheet is read **by name**, so the sheet order doesn't matter. Both workbooks hold licensed CEIC, Haver Analytics and FocusEconomics data, so they aren't in the Git repository; get them from whoever maintains the data.

### Online sources

| Source | Used by | What |
|---|---|---|
| IMF WEO SDMX API (`api.imf.org`, dataflow `WEO/9.0.0`) | `gdp_growth`, `ppp_weighted_forecast` | Annual PPP GDP (`PPPGDP`), used as the weights for the regional averages |
| CBOE (`cdn.cboe.com`) | `vix_history` | Daily VIX history |
| BIS API (`stats.bis.org`) | `policy_rate`, `liquidity` | China policy rate; global liquidity indicator |
| IIF (`iif.com`) | `capital_flows` | Monthly EM portfolio flows workbook |

Everything is downloaded fresh on every run; nothing is cached.

### Section 2 inputs

**The BoP and IIP workbooks** sit in `cfm_data/BOP & IIP data/` (or the folder set in `IIPBOP` in `.env`). There are eight, one per dataset, each with **one sheet per economy**, named like `Korea (KR)`:

| Workbook | Used by |
|---|---|
| `IMF BOP Quarterly.xlsx`, `IMF BOP Annual.xlsx` | `bop_quarterly()`, `bop_annual()` |
| `IMF IIP Quarterly.xlsx`, `IMF IIP Annual.xlsx` | `iip_quarterly()`, `iip_annual()` |
| `CB BOP Quarterly.xlsx`, `CB IIP Quarterly.xlsx` | `cb_bop_quarterly()`, `cb_iip_quarterly()`, which fill blanks in the IMF quarterly data (see **Central-bank fill** below); the `Chinese Taipei (TW)` sheet of `CB BOP Quarterly.xlsx` also gives Chinese Taipei's quarterly BoP |
| `CB BOP Annual.xlsx`, `CB IIP Annual.xlsx` | only their `Chinese Taipei (TW)` sheets: Chinese Taipei's annual BoP and its IIP |

- **Reading:** `read_bop_iip("<workbook name>")` reads every economy sheet of a workbook and stacks them into one table.
- **SEACEN only:** `remove_non_seacen()` keeps the sheets whose economy is in `SEACEN_ECONOMIES` (the 19 SEACEN economies, spelled as in the sheet names), so the non-SEACEN economies in the IMF workbooks (e.g. Brazil, the G7) are left out. Both functions take an `economies` list to use a different set.
- **Gaps:** the IMF workbooks have no Chinese Taipei or Myanmar sheet.
  - **Chinese Taipei** comes from the `Chinese Taipei (TW)` sheets of the central-bank workbooks, read by `read_taiwan()` (`TAIWAN_WORKBOOKS` in `data_section_2.py`): BoP from `CB BOP Quarterly` and `CB BOP Annual`, IIP from `CB IIP Annual`. There is no quarterly IIP for Chinese Taipei, so in the quarterly IIP tables each quarter shows that year's annual position.
  - **Item names:** the items are matched to the `Taiwan BoP` and `Taiwan IIP` sheets of the mapping workbook. The annual BoP sheet adds a suffix like `(f7)` to each item and leaves the code off a few (`Services` for `Services (SV)`); `bop_annual()` allows for both.
  - **Myanmar** has no data and appears as empty rows.
- **Central-bank fill (quarterly BoP and IIP):** `fill_from_central_bank()` fills blank cells in the IMF quarterly tables from the central-bank workbooks (the items listed in the `DATA` workbook), matching the same economy, item and quarter. It runs first, before the half-year sums and the carry-forward below.
  - **Only blanks:** an IMF value is never replaced, and quarters the IMF table doesn't have aren't added.
  - **Signs:** some central banks record BoP assets with the opposite sign to the IMF (e.g. Cambodia, Malaysia and Vietnam). For each economy and side (assets, liabilities, current account), the quarters where both sources have a value decide: if at least 90% agree in sign (`CB_SIGN_AGREEMENT`) the values are used as they are; if at least 90% disagree they're reversed; otherwise, or with fewer than 8 such quarters (`CB_MIN_OVERLAP`), that side isn't filled.
  - **Check:** the run prints each economy filled (e.g. `IIP quarterly: Sri Lanka filled from its central bank (9 items)`). The `cb_filled` worksheet lists every item with blanks the central bank has values for: `Dataset`, `Economy`, `Item`, `Quarters`, `Count` and `Sign` (`as reported`, `reversed`, or not filled). Some central banks report 0 where the IMF is blank, so a filled cell can be a zero.
  - **Half-years:** a fill doesn't always reach a half-year: if the other quarter of that half is still blank, the half-year stays blank (see **Half-years (BoP)** below).- **Latest quarter (quarterly IIP):** positions are stocks, so an economy that hasn't reported the latest quarter yet keeps its latest position. `fill_to_latest_quarter()` carries each item's last value forward to the latest quarter any economy has data for. For example, if Cambodia has 1Q2026 but not 2Q2026, its 2Q2026 repeats 1Q2026. Chinese Taipei's latest annual position fills the quarters after it in the same way. This fill also feeds the half-yearly and regional totals.
  - **What isn't filled:** gaps before an item's last value, economies with no data at all, and the BoP tables (flows aren't carried forward).
  - **Check:** the run prints each economy it filled and from which quarter (e.g. `IIP quarterly: Cambodia carried forward from 1Q2026 to 2Q2026 (23 items)`). The `iip_missing` worksheet lists every filled item, like `fsi_missing` for the FSI: `Economy`, `Item`, `Last available` (the last quarter with data), `Value used`, `Quarters filled` and `Count`. Check it before publishing.
- **Licensed data:** the workbooks are git-ignored, like every `.xlsx`.

**The other sources** come from paths in `.env`, so they can live anywhere (for example on a shared drive):

| Setting | What it points to |
|---|---|
| `DATA` | The workbook listing the central-bank BoP and IIP items to use (sheets `BOP` and `IIP`). |
| `AUTOMATION` | The mapping workbook (sheets `BoP edit`, `IIP edit`, and `Taiwan BoP` and `Taiwan IIP`, which map the Chinese Taipei items). |
| `IIPBOP` (optional) | Another folder holding the eight BoP and IIP workbooks, instead of `BOP & IIP data`. |

**What it builds:** `main(year_use)` returns seven tables, from `year_use` (default 2019, `--section2-year`) onwards. Each is uploaded to the worksheet of the same name:

| Worksheet | Contents |
|---|---|
| `quarterly_type_half` | IIP and BoP by economy and item, by half-year (`1H2025`, `2H2025`) |
| `quarterly_type_quarter` | IIP and BoP by economy and item, by quarter |
| `quarterly_region_half` | IIP and BoP assets, liabilities and current account by regional group, by half-year |
| `annual_type_full` | Annual IIP and BoP by economy and item |
| `annual_region_full` | Annual IIP and BoP by regional group |
| `iip_missing` | Which quarterly IIP items were filled up to the latest quarter, and with what (see **Latest quarter** above) |
| `cb_filled` | Which quarterly BoP and IIP blanks were filled from the central-bank workbooks, and with which sign (see **Central-bank fill** above) |

**Regional groups** (`REGION_GROUPS` in `data_section_2.py`), as in the SEACEN Capital Flows Monitor:

| Group | Economies |
|---|---|
| Asian Advanced Economies (labelled `Asian Advance Economies` in these tables) | Hong Kong, Korea, Singapore, Chinese Taipei |
| ASEAN5 Economies | Indonesia, Malaysia, Philippines, Thailand, Vietnam |
| Asian EDMEs | Cambodia, Lao PDR, Mongolia, Nepal, Sri Lanka |
| China, India | themselves |
| Asia-Pacific | all 16 above; also the economies summed for the current account |

- **Left out of the groups:** Brunei, Myanmar and Papua New Guinea. They stay in the by-economy tables (`SEACEN_ECONOMIES` still reads all 19).
- **Spelling:** the groups are summed after `South Korea` is renamed `Korea`, so `REGION_GROUPS` uses `Korea` (and the tables' own spellings `Hong Kong SAR (China)`, `Taiwan`, `Laos`). An economy spelled differently from the table is silently left out of its group, with no error.
- **Half-years (BoP):** `half_year_sums()` pairs each year's Q1 with Q2 (`1H`) and Q3 with Q4 (`2H`) by their dates. A half-year is built once both of its quarters are in the table, and an economy that has reported only one of the two gets a blank for that half-year, so it drops out of that half-year's group totals instead of adding a one-quarter sum. Check the latest half-year's group totals when an economy is late.

## Functions and outputs

`load_all(raw_path, fsi_path, fsi_cutoff)` runs everything and returns a dict with these keys:

Sizes and latest periods are as of the latest upload (<!--live:*:updated-->28 Oct 2026<!--/live-->). In the dashboard's **Data pipeline** tab they're filled in from the upload log, so they stay current; in this file they show the values when it was last edited.

| Key | Function | Rows × columns | Covers to | Contents |
|---|---|---|---|---|
| `gdp_growth` | `gdp_growth()` | <!--live:gdp_growth:shape-->95 × 3<!--/live--> | <!--live:gdp_growth:covers-->3Q2026<!--/live--> | Quarter, Region, Value: quarterly real GDP growth (%) for Asia, China, India, ASEAN-5, Asian Advanced Economies |
| `vix` | `vix_history()` | <!--live:vix_data:shape-->442 × 2<!--/live--> | <!--live:vix_data:covers-->Oct 2026<!--/live--> | Date, CLOSE: monthly average VIX, **latest month first** |
| `policy_rate_all` / `_1` / `_2` | `policy_rate()` | <!--live:policy_rate1:shape-->811 × 3<!--/live--> | <!--live:policy_rate1:covers-->Oct 2026<!--/live--> | Region, Date, Value: policy rates from Jan 2022. `_1` and `_2` are the two region subsets (the size shown is the full table) |
| `fx` | `forex_exchange()` | <!--live:fx:shape-->77 × 3<!--/live--> | <!--live:fx:covers-->2026<!--/live--> | Year, Region, Value: % change of the exchange rate within each year (+ = local currency appreciated) |
| `cds` | `cds()` | <!--live:cds:shape-->1809 × 3<!--/live--> | <!--live:cds:covers-->Sep 2026<!--/live--> | Date, Region, Value: 5-year sovereign CDS (bps) |
| `liquidity` | `liquidity()` | <!--live:liquidity:shape-->41 × 2<!--/live--> | <!--live:liquidity:covers-->2026-Q1<!--/live--> | TIME_PERIOD, OBS_VALUE: BIS global liquidity (year-on-year %), last 11 years |
| `fsi` | `financial_stress_index()` | <!--live:fsi:shape-->200 × 13<!--/live--> | <!--live:fsi:covers-->Aug 2026<!--/live--> | Financial Stress Index per economy plus Asia, Asian Advanced Economies, ASEAN-4; Jan 2010 to the cutoff |
| `fsi_missing` | `fsi_missing_values()` | <!--live:fsi_missing:shape-->5 × 6<!--/live--> |  | Which FSI inputs were filled up to the cutoff, and with what |
| `bond_yields` | `sovereign_bond_yields()` | <!--live:sovereign_bond_yields:shape-->65 × 3<!--/live--> | <!--live:sovereign_bond_yields:covers-->YTD2026<!--/live--> | Year, Region, Value: change in the 5-year yield (percentage points) within each year |
| `stock_index` | `stock_price_index()` | <!--live:stock_price_index:shape-->77 × 3<!--/live--> | <!--live:stock_price_index:covers-->YTD2026<!--/live--> | Year, Region, Value: % change of the benchmark stock index within each year |
| `capital_flows` | `capital_flows()` | <!--live:capital_flows:shape-->321 × 3<!--/live--> | <!--live:capital_flows:covers-->Sep 2026<!--/live--> | Date, Portfolio Debt, Portfolio Equity: USD billion |
| `inflation_forecast` | `ppp_weighted_forecast("Inflation forecast")` | <!--live:inflation_forecast:shape-->7 × 3<!--/live--> | <!--live:inflation_forecast:covers-->2025-2027<!--/live--> | Groups × (last, this, next year): FocusEconomics inflation forecast |
| `gdp_growth_forecast` | `ppp_weighted_forecast("GDP growth")` | <!--live:gdp_growth_forecast:shape-->7 × 3<!--/live--> | <!--live:gdp_growth_forecast:covers-->2025-2027<!--/live--> | Same for GDP growth |
| `cpi_yoy` | `cpi_inflation()[0]` | <!--live:cpi_yoy:shape-->17 × 47<!--/live--> | <!--live:cpi_yoy:covers-->Sep 2026<!--/live--> | Economies × months: CPI inflation YoY (%) |
| `cpi_yoy_3mma` | `cpi_inflation()[1]` | <!--live:cpi_yoy_3mma:shape-->17 × 47<!--/live--> | <!--live:cpi_yoy_3mma:covers-->Sep 2026<!--/live--> | 3-month moving average of `cpi_yoy` |
| `cpi_gaps` | `cpi_inflation()[2]` | dict | | Months still missing a YoY, per economy |

### How each table is calculated

#### GDP growth (`gdp_growth`)

1. **Reading the sheet.** `read_gdp_sheet()` reads the `GDP` sheet. It can hold several CEIC downloads side by side (e.g. one for most economies and one for Vietnam). Each download starts with a `Region` column holding its own dates and header rows, which need not line up with the others, so each is read on its own and they're joined by date. An economy must appear only once across the sheet. The 12 economy columns used are listed in `GDP_COLUMNS`.
2. **Growth rates.** Each economy's `Unit` row decides how its column is read.
   - `%`: the column already holds YoY growth rates.
   - `Prev Year=100`: an index against the same quarter a year earlier; growth = value − 100 (105.2 is 5.2%).
   - Any other unit (e.g. `MYR mn`): GDP levels, which become YoY growth (each quarter vs the same quarter a year earlier). The levels must be real (constant-price) GDP: nominal levels give nominal growth.

   Each series must be single-quarter growth, not year-to-date: a year-to-date series makes every quarter after the first show cumulative growth instead.
3. **Weights.** Annual PPP GDP from the IMF WEO, used as the weight for all four quarters of that year, from 2022 to the current year.
4. **Groups.**
   - **Asia:** PPP-weighted average of all 12 economies.
   - **ASEAN-5:** Indonesia, Malaysia, Philippines, Thailand, Vietnam.
   - **Asian Advanced Economies:** Hong Kong, Korea, Singapore, Chinese Taipei.
   - **China and India:** their own growth.
   - **Missing members:** a group is blank in any quarter where one of its members has no data yet (e.g. Asia and ASEAN-5 while China or Vietnam hasn't reported). It is not re-weighted over the rest and the missing economy isn't counted as 0%.

#### Yearly change tables (`forex_exchange`, `sovereign_bond_yields`, `stock_price_index`)

- **Value:** the change from the first to the last month with data in each year.
  - Stock indices: % change.
  - Bond yields: difference in percentage points.
  - FX: % change of the rate, computed as first ÷ last, so a positive value means the local currency appreciated.
- **YTD label:** stocks, bonds and FX label an unfinished year `YTD2026`. A year counts as unfinished when the sheet has no December row for it yet.
- **Order:** regions are ordered by their value in the latest year, highest first. `Region` is an ordered categorical.
- **Stock indices sheet:** `stock indices` holds two downloads side by side. On the left is the CEIC block, with economies in the `Region` row. On the right is the Haver/MSCI Vietnam block, described in the `.DESC` row. Each block has its own date column, and the two are joined by month.

#### Policy rates

- **China:** the `Policy Rate` sheet has no China rate, so China comes from the BIS API.
- **Chinese Taipei:** `Taiwan (China)` is renamed `Chinese Taipei`, as in every table (see **Chinese Taipei** below).
- **Region subsets:** `POLICY_REGIONS_1` and `POLICY_REGIONS_2` use the names in the data: `European Union`, `South Korea` and `Chinese Taipei`.
- **Dashboard views:** the dashboard builds its own "Selected Region 1/2" views from the full table, in `processed_data.py`. It renames `South Korea` to `Korea` when loading, so Korea is included, but it looks for `Euro Area`, which the data calls `European Union`, so the Euro Area is left out (a known issue).

#### Chinese Taipei

Every table names this economy `Chinese Taipei` (the constant `TAIWAN` in `cfm_data.py`). The source workbooks call it `Taiwan (China)`, `Taiwan` or `Taiwan, China`; each reader renames it as it reads the sheet. The column names used to look it up in the workbooks (e.g. in `FX_REGIONS`, `FSI_COUNTRIES` and `FLOW_COUNTRIES`) keep the source spelling.

#### Financial Stress Index (`financial_stress_index`)

For each economy, the FSI adds up five standardised components:

1. **Yield spread:** the 10-year yield minus the US 10-year yield.
2. **Stock market fall:** the negative log change of the stock index.
3. **EMPI (exchange market pressure):** FX depreciation minus the change in foreign reserves (ORA).
4. **Financial-sector beta:** a rolling 13-month beta of the financial-sector index on the market index. Values of 1 or below are set to 0.
5. **Stock volatility:** the GARCH(1,1) conditional variance of stock returns.

**Built series:** some economies have no ready-made financial-sector index, so one is built:
- **Singapore:** Straits Times growth × the financials' share of turnover.
- **Thailand:** banking, finance and insurance index growth, weighted by market cap.
- **Indonesia:** the old `(DC)` index until it stops, then the new one.

**Group averages:** "Asian Advanced Economies" (Hong Kong, Singapore, South Korea, Chinese Taipei) and "ASEAN-4" (Indonesia, Malaysia, Philippines, Thailand) are simple averages.

**Cutoff:** every input is cut at the cutoff month. Any series that stops before it is filled forward with its last value, and `fsi_missing_values()` lists each series filled that way.

- **Automatic by default** (`FSI_CUTOFF = None`, see `fsi_auto_cutoff()`). The cutoff follows the date of the run, not the data:
  - **After the 7th of the month:** last month. For example, a run on 18 November covers up to October.
  - **On or before the 7th:** the month before last. For example, a run on 7 November covers up to September.
  - The day is `FSI_CUTOFF_DAY` (7).
- **Inputs that lag:** any input without data for the cutoff month (e.g. reserves (ORA), or the Thai market caps that stopped in Jul 2023) is carried forward and reported. Check `fsi_missing` after each run.
- **Latest upload:** the cutoff was **<!--live:fsi:covers-->Aug 2026<!--/live-->**. The run prints the cutoff it chose and the inputs it carried forward; `fsi_missing` keeps the same list.
- **Override:** to force a month, set `FSI_CUTOFF = "YYYY-MM"` or pass `--cutoff YYYY-MM`.

#### Forecasts (`ppp_weighted_forecast`)

- **Coverage:** reads a FocusEconomics sheet for last year, this year and next year.
- **Groups:** each group is a PPP-weighted average, using that year's IMF WEO PPP GDP. Membership is listed in `FORECAST_GROUPS`.
- **Missing forecasts:** an economy with no forecast for a year is left out, and the rest of its group is re-weighted.
- **Reuse:** works for any sheet with the same layout, e.g. `ppp_weighted_forecast("Current account")`.

#### CPI inflation (`cpi_inflation`)

1. **YoY:** each month vs the same month a year earlier, `((x / x 12 months ago) − 1) × 100`. Rows that are already year-on-year are handled differently:
   - Unit `Prev Year=100` (China): YoY = value − 100.
   - Unit `%` (Vietnam): the value is the YoY rate itself.
2. **Vietnam's earlier months:** Vietnam's months before the `Inflation` sheet's data starts (Nov 2025) are filled from the `VN CPI` sheet. Where both sheets have a month, the `Inflation` sheet wins.
3. **3-month average:** the 3-month moving average of the month and the two before it. All three months must have a value.
4. **Gaps:** months still missing a YoY after the first year are returned in `cpi_gaps`, and the run prints them.

## Settings to update

These constants at the top of each section control the output:

| Constant | Now | When to change |
|---|---|---|
| `FSI_CUTOFF` | `None` (automatic; latest upload: <!--live:fsi:covers-->Aug 2026<!--/live-->) | Only to override the automatic cutoff (or pass `--cutoff`) |
| `FSI_CUTOFF_DAY` | 7 | Day of the month after which the automatic cutoff moves to last month (up to this day it's the month before last) |
| `GDP_FIRST_YEAR` | 2022 | First year of quarterly GDP growth |
| `FX_FIRST_YEAR`, `STOCK_FIRST_YEAR`, `YIELDS_FIRST_YEAR` | 2020, 2020, 2021 | First year of the yearly-change tables |
| `POLICY_START` | 2022-01-01 | First month of the policy rate tables |
| `LIQUIDITY_YEARS` | 11 | How far back the BIS liquidity series goes |
| `FLOW_COUNTRIES` | 11 economies | Which IIF economies are summed into the portfolio flows |
| `FORECAST_GROUPS`, `ASEAN5_GDP`, `ADVANCED_ASIA_GDP` | — | Group membership |

The forecast years (last, this and next year) and the GDP weights' last year follow today's date automatically.

## Things that can crash it

| Symptom | Cause | Fix |
|---|---|---|
| `PermissionError: [Errno 13] Permission denied: '...xlsx'` | The workbook is open in Excel, or a cloud-sync service (e.g. OneDrive) is syncing it | Close it in Excel or wait for the sync. Alternatively, copy it and pass the copy with `--raw` / `--fsi` |
| `OSError: [Errno 22] Invalid argument` when reading a workbook | The file is a cloud-sync "online-only" placeholder that isn't downloaded | Make it available offline (in OneDrive: right-click the file → **Always keep on this device**) |
| `ConnectionResetError`, `ChunkedEncodingError`, `ReadTimeout` | A download was cut off | Run again. There's no automatic retry |
| `ValueError: ... did not return an Excel file; the IIF link may have changed` | IIF moved or renamed its portfolio flows file | Find the new link on iif.com and update `IIF_FLOWS_URL` |
| `HTTPError 404` from `api.imf.org` | The IMF released a new WEO dataflow version and retired `9.0.0` | Update the version in `IMF_WEO_URL` |
| `KeyError` with a sheet name (e.g. `'Worksheet named 'GDP' not found'`) | A sheet was renamed | Rename it back, or update the `sheet_name=` in the function |
| `KeyError` with an economy or column name | A column header changed in a download (e.g. CEIC renamed a series) | Update the matching constant: `GDP_COLUMNS`, `FX_REGIONS`, `FSI_STOCK_KEYS` / `FSI_FINANCIAL_KEYS`, `FSI_COUNTRIES`, `FORECAST_IMF_CODES` |
| `StopIteration` in `stock_price_index` or `_read_monthly_sheet` | The `.DESC` (Vietnam stock block) or `Region` header row is missing | Restore the header row in the sheet |
| `ValueError: could not convert string to float` in the FSI or forecasts | A row was added to or removed from the top of a sheet, so a text row is read as data | See the layout assumptions below |
| `ModuleNotFoundError: No module named 'arch'` | `arch` isn't installed in the Python being used | `pip install arch` |

### Sheet-layout assumptions (positions, not labels)

Most of the code finds columns by name, but these parts still rely on **positions**. Inserting or deleting rows or columns in these places will crash the code or, worse, read the wrong data:

| Where | Assumption |
|---|---|
| `GDP` sheet | Header on row 2; the first 13 columns are Date + the 12 economies |
| `Policy Rate` sheet | Columns 1, 3, 4 (description, unit, last update) are dropped; column 2 is the region; the rest are months |
| `CDS`, `Yields YTD` | Header on row 2 (Haver layout, dates like `Jan-2010`) |
| `Inflation forecast`, `GDP growth` | Header on row 2; the 3 rows after it are `.T1`, `.TN`, `.LSOURCE`; years written as two digits (`25`) |
| `00 dlx.xlsx` → `00 dlx` sheet | Columns 1, 2, 4 are Date, Indonesia 10Y, Philippines 10Y; 3 metadata rows |
| `00 dlx.xlsx` → `Yields2` | First 11 columns; 2 metadata rows |
| `00 dlx.xlsx` → `Stock Price Indexes`, `FX`, `ORA` | 3 (stocks) or 2 (FX, ORA) metadata rows under the header |
| IIF `Country Flows_nw` | Country names on row 4, Equity/Debt labels on row 5, data from row 6 |

## Things that give wrong numbers without an error

These are worth checking whenever the data is refreshed:

1. **Thailand market caps stopped in Jul 2023.** The three `SET: Market Capitalization` series (Banking, Finance and Securities, Insurance) haven't updated since Jul 2023. Their Jul 2023 values are carried forward to the cutoff, so Thailand's financial-sector index has used fixed sector weights since then. `fsi_missing` lists this every run. Check at the source whether these series were discontinued.
2. **FSI cutoff filling.** Any FSI input that's behind (e.g. China's reserves, ORA) repeats its last value up to the cutoff. Those months' FSI is partly carried-forward data. Check `fsi_missing` before publishing.
3. **FX counts a missing month as 0.** If an exchange rate is missing in the first or last month of a year, the "change" becomes ±100% or the full level. Bond yields and stocks skip missing months instead. Changing FX to match them is a two-line fix in `forex_exchange()`.
4. **Vietnam CPI comes from two sources.** Before Nov 2025 it's from `VN CPI`; from Nov 2025 it's from `Inflation`. If both are updated inconsistently, there can be a jump where they meet.
5. **Unit detection in CPI and GDP.** A CPI row counts as already-YoY only if its unit is exactly `Prev Year=100` or `%`; a GDP column only if its unit is exactly `%` or `Prev Year=100`. If CEIC changes a unit label, the YoY formula is applied to a YoY rate, giving nonsense numbers without an error. For GDP, also check that every level column is real (constant-price) GDP: a nominal series gives nominal growth, which is too high for fast-inflating economies, and this raises no error either.
6. **Partial group averages and totals.**
   - Forecasts re-weight when an economy is missing, so a group's figure can be based on fewer economies than usual.
   - The FSI's Asian Advanced Economies and ASEAN-4 simple averages also skip missing economies.
   - The Section 2 group totals are sums, so an economy without data (e.g. one that hasn't reported the latest half-year's second quarter) is left out of that period's total. Quarterly GDP growth groups are left blank instead.
7. **Region names differ between tables.** Matching across tables (e.g. in the dashboard's colour map) needs care:

   | Table | Korea | Hong Kong | ASEAN group |
   |---|---|---|---|
   | GDP growth | Korea | Hong Kong | ASEAN-5 |
   | Forecasts | Korea | Hong Kong | ASEAN5 |
   | FSI | South Korea | Hong Kong SAR (China) | ASEAN-4 |
   | Policy rate | South Korea | — | — |
   | Stock / FX / CPI | South Korea | Hong Kong SAR (China) | — |

   Chinese Taipei is the exception: it's spelled the same in every table (see below). The dashboard doesn't show these differences: as it loads the sheets, it renames `South Korea` to `Korea` and `Hong Kong SAR (China)` to `Hong Kong` (`CHART_NAMES` in `processed_data.py`), so its charts use one spelling.

8. **IIF revises its data.** Portfolio flows for past months change between downloads, sometimes by tens of billions, so every rerun can change past values.
9. **VIX is sorted latest-first**, unlike every other time series.

## Method notes and open questions

These are methodology choices worth reviewing; they aren't code bugs:

- **FSI beta:** the covariance divides by *n* (`bias=True`) but the variance by *n − 1* (`ddof=1`), so every beta is scaled down slightly.
- **FSI financial-index base:** Singapore's built index resets to 100 at Dec 2008, but Thailand's never resets.
- **FSI beta threshold:** months where the beta can't be computed (missing data) become 0 rather than staying blank, because NaN fails the `> 1` test.
- **FSI GARCH:** fitted with a constant mean and `lags=1`. A comment in the original notes that an AR mean may be intended (`## need to review maybe mean = 'AR'`).
- **CPI 3-month average:** needs all three months. Excel's `AVERAGE` would average whichever months exist; use `rolling(3, min_periods=1)` to match Excel.
- **GDP growth PPP weights:** each year's annual PPP GDP is applied to all four quarters (no interpolation within the year).
