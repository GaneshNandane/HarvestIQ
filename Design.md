# HARVESTIQ – PHASE 1
## Design Document
### Dry Chilli Trading Analytics – Sri Lakshmi Chilli Traders, Guntur

| Document detail | Information |
|---|---|
| Project code | HarvestIQ |
| Client | Sri Lakshmi Chilli Traders, Guntur |
| Release | Phase 1 / Release 1.0 |
| Team | Team 2 |
| Mentor | Chandan Mishra Sir |
| Team SPOC | Saniya Inamul Rub |
| Document version | 1.2 |
| Document status | Working draft for team review and client approval |
| Prepared on | 24 December 2026 |

---

## 1. Purpose of this document

The client’s Business Requirements Document (BRD) explains what Sri Lakshmi Chilli Traders needs from HarvestIQ Phase 1. This design document explains how Team 2 plans to complete that work.

The document is based on the BRD, the client’s written answers shared by the team, and the task instructions shown on the project dashboard. It is a plan. It does not mean that the data has already been cleaned, the calculations have been completed or the dashboard has been built.

The team will review this document and send it to the client for written approval. As instructed on the dashboard, work beyond the first working data slice will remain paused until the client’s approval or written OK is received.

## 2. Project background and objectives

Sri Lakshmi Chilli Traders buys and sells dry chilli at the Guntur market. Some purchased chilli is sold directly and some is kept in hired cold storage before sale. The client wants to understand purchase prices, sales margins and whether the money earned from holding chilli in cold storage is greater than the cost of holding it.

The objectives for Phase 1 are:

1. Bring the twelve monthly ledger files into one checked and organised set of data.
2. Account for every source row and explain any correction or exclusion.
3. Compare purchase prices with the relevant Guntur market price for the same variety and date, using the grade rules in the BRD.
4. Collect daily Guntur market prices and arrivals for the required period.
5. Calculate sales margins and payment/receipt time measures.
6. Show the costs and result of each cold-storage lot.
7. Show, by variety, whether holding the chilli in storage gave a better result than selling on the purchase day.
8. Provide a dashboard, a findings report of no more than six pages and a data quality note.

## 3. Project scope

### 3.1 Work included in Phase 1

- Load and check all twelve monthly ledger files.
- Collect public daily dry-chilli prices and arrivals for Guntur.
- Clean and standardise the data and prepare documented tables.
- Calculate purchase-price comparisons, sales measures and cold-storage results.
- Build a Streamlit dashboard for the partners.
- Prepare the findings report and data quality note.
- Keep processing logs, automated checks and a decision log.
- Make the work reproducible so a reviewer can rebuild the outputs.

### 3.2 Work not included

- Export documentation, because the required information is not in the supplied files.
- Actual cold-storage rent invoices. The standard rent rule in the BRD will be used.
- Price or arrivals forecasting. The BRD places forecasting in Release 2.0, not this release.

Any new request outside this scope will be recorded and discussed with the mentor and client before it is added.

## 4. Source data and inputs

### 4.1 Client ledger files

The BRD states that the client supplied a ZIP file named `SLCT_ledger_Dec25_Nov26.zip`. It contains twelve monthly ledger exports from December 2025 to November 2026, with 4,350 rows in total.

The BRD describes these fields and the issues seen in the first inspection:

| Field | What it contains | Issue described in the BRD |
|---|---|---|
| `TXN_DATE` | Transaction date | Several date formats |
| `TYPE` | Purchase or sale | Labels include Purchase, Kharidu, PUR, Sale and Ammakam |
| `PARTY_NAME`, `MOBILE` | Farmer or buyer details | Personal information; must be protected |
| `VARIETY` | Chilli variety | Different names/spellings, such as Teja, S17, TEJA; 334, Sannam, S4; 341, Byadgi type, Kaddi |
| `GRADE` | Chilli grade | Labels include Best, A, Super, Fancy, Medium, Tallu and Seconds |
| `QTY`, `UNIT` | Quantity and unit | Bag, quintal or kg |
| `RATE` | Transaction rate | Per-kg and per-quintal values are mixed and not marked |
| `COLD_STORAGE` | Storage information | May contain Y, a storage name, a lot code or blank |
| `STALK` | Stalk condition | With stalk, Stemless, SL or blank |

These are the fields and examples described in the BRD. The team will confirm the actual columns and values from the supplied files before finalising the detailed mappings.

### 4.2 Public market data

The team will obtain daily wholesale dry-chilli prices and arrivals for Guntur APMC from Agmarknet or the corresponding “Variety-wise Daily Market Prices” data on data.gov.in. The required ledger period is 1 December 2025 to 30 November 2026; the BRD also says to download data through the latest available date.

For each download, the team will record the source, download date, selected market and category, date range, units and missing dates. Public data will not be edited by hand.

### 4.3 Other records and formats

The BRD refers to the client’s current daily purchase register and monthly cold-storage stock sheet, with formats in `SriLakshmiChilli_report_formats.pdf`. The client has said that no additional daily purchase-register format is available beyond the files and requirements already provided. The team will work with the supplied formats and will not assume that an additional register exists.

The client has also confirmed that there is no separate godown register beyond the files already supplied.

## 5. Data flow

1. **Input files:** Twelve monthly client ledger exports (December 2025–November 2026), cold-storage details available in those files, and daily Guntur dry-chilli prices and arrivals from Agmarknet or data.gov.in.
2. **Cleaning steps:** Keep source files unchanged; load and count the rows; standardise dates, transaction types, varieties, grades and units; apply the agreed rate rule; check duplicates, test rows, blanks and invalid values; record each correction or exclusion with its reason.
3. **Output tables:** Purchase and sales transactions, cold-storage lots, farmers and buyers identified by codes, varieties, a calendar, daily market prices, and a data-quality log. The tables will be created and documented using SQL.

### 5.1 Planned processing flow

**Receive files → Load data → Validate and clean → Store checked tables → Apply business rules and calculate measures → Prepare dashboard and reports**

The original client files and downloaded public source files will be kept unchanged. Corrections will be made through code, with a reason recorded for each rule.

## 6. Data loading, cleaning and validation

The team will follow the requirements R1–R5 in the BRD.

### 6.1 Loading

- Process all twelve monthly files as received. Do not edit the original files by hand.
- Record the source filename, month, number of rows read, number loaded, errors and processing status.
- Check that each expected monthly file is present and readable.

### 6.2 Standardising the fields

- **Dates:** Convert dates that can be read reliably into one standard date format. Flag dates that cannot be interpreted; do not guess them.
- **Transaction type:** Map Purchase, Kharidu and PUR to purchase, and Sale and Ammakam to sale, after checking the records.
- **Variety:** Prepare a mapping list for spelling and naming differences. Keep unclear cases for review rather than treating them as confirmed matches.
- **Grade:** Prepare a grade mapping based on the source values and a team decision. The client has asked the team to choose a sensible grouping for grades where no rule has been supplied. The chosen grouping must be written in the decision log before it is applied.
- **Quantity:** Convert quantities to quintals for analysis. One bag is 40 kg; one quintal is 100 kg.
- **Rate:** Apply the BRD rule: a rate below ₹1,000 is treated as per kg; a rate of ₹1,000 or more is treated as per quintal. Keep the original rate and the interpreted unit for checking.
- **Stalk:** Standardise values such as With stalk, Stemless and SL only after confirming their meaning from the source data. Do not assume the meaning of an unclear or blank value.

### 6.3 Duplicates, test rows and other errors

- Identify exact duplicate rows and test rows. Set them aside and list them, with a reason.
- Run checks for each column every time the pipeline runs. A failed required check must stop the run and show a clear message.
- Every source row must be accounted for as loaded, loaded with a stated correction, or set aside with a reason.
- The monthly row counts must reconcile to the source files.
- Keep original values available so a reviewer can understand what was changed in the processed data.

### 6.4 Data quality note

The data quality note will list every issue found, how the team handled it and how many rows were affected. It will include missing values, invalid dates, duplicate/test rows, unclear mappings, unit/rate issues, unmatched lots and missing market days where applicable.

## 7. Market data collection and comparison

### 7.1 Collection

The team will collect daily modal prices and arrivals for dry chillies at Guntur APMC for the same twelve-month period. The BRD names Agmarknet as the source and also allows the corresponding data.gov.in dataset.

The market table will store the market and date, variety/category, minimum price, maximum price, modal price, arrivals, units and source details where available. The team will also record when the data was downloaded and which dates are missing for each market/category.

### 7.2 Price units

Agmarknet prices are stated in the BRD as per quintal. Public prices will be checked and converted to the client’s comparison unit before any comparison. The conversion method and units will be included in the data quality note.

### 7.3 Which market price will be used

The BRD’s grade rules and the client’s later clarification will be applied as follows:

| Client transaction grade/category | Market price used |
|---|---|
| Best | Guntur maximum price |
| Medium | Guntur modal price |
| Tallu | Guntur minimum price |
| Variety 341 | Guntur “Byadgi” where Guntur publishes it; otherwise “Other” |

The client has specifically confirmed that Tallu chilli sold to masala companies should be compared with the minimum market price.

For stemless chilli, the BRD says it is worth about 8% more than chilli with stalk. The comparison will use the market price plus 8% where the record is confirmed as stemless.

### 7.4 Missing market dates

The client has asked the team to use the previous trading day as an assumption when a required market date is missing. The team will record the actual source date used for the comparison and flag the use of a previous-day price. Missing dates will still be listed in the data quality note; no market price will be invented.

## 8. Database and planned tables

The BRD requires documented SQL tables for purchases, sales, cold-storage lots, farmers and buyers (codes only), varieties, a calendar and daily public prices. Each measure must be defined once and calculated in one place.

The team plans to use DuckDB over Parquet. Final column names and relationships will be confirmed after inspecting the actual files.

| Planned table | Purpose |
|---|---|
| `purchases` | Standardised purchase records, including date, variety, grade, quantity, unit, rate and available transaction references. |
| `sales` | Standardised sale records, including date, variety, grade, quantity, unit, rate and available transaction/lot references. |
| `storage_lots` | Cold-storage lot details, purchase value, quantity, holding period, rent, estimated weight loss, interest, sale value and result where the source data supports the calculation. |
| `farmers` | Farmer codes only; no farmer names or phone numbers in outputs. |
| `buyers` | Buyer codes and permitted non-personal grouping fields, where needed. |
| `varieties` | Standard variety names and documented source-name mappings. |
| `calendar` | Date fields needed for consistent daily, weekly and monthly reporting. |
| `daily_market_prices` | Daily Guntur market prices, arrivals, category, units and source/download details. |
| `data_quality_log` | Row/file reference, issue, original value where safe, action taken, reason and number of affected rows. |

The design may use additional staging or processing tables if needed. The final schema will be documented in SQL.

## 9. Business rules and calculations

The following rules come from the BRD unless a later client clarification is noted.

### 9.1 Quantity and rate rules

- 1 bag = 40 kg.
- 1 quintal = 100 kg.
- A rate below ₹1,000 is treated as per kg.
- A rate of ₹1,000 or more is treated as per quintal.
- All quantities and rates will be brought to consistent units before calculations.

### 9.2 Purchase-price comparison

Compare the purchase price per quintal with the selected Guntur benchmark for the same variety and date, using the grade/category rules in Section 7. The result will show the difference between the client’s purchase price and the market benchmark.

### 9.3 Sales gross margin

Gross margin on sales is defined in the BRD as:

**Sale price − average buying price of the same variety in that month.**

The team will define this calculation once in the analytical layer and use the same result in the dashboard and report.

### 9.4 Payment and receipt time

- Days from purchase to payment.
- Days from sale to receipt.

These measures will be calculated only where the required dates are present and can be matched. Missing or unclear dates will be flagged.

### 9.5 Cold-storage costs

For each lot, calculate and show:

- Buying value.
- Months held.
- Rent: ₹180 per bag per season, for a season of up to 9 months.
- Weight loss: 1% per month.
- Interest: 12% per year on the buying value.
- Sale value.
- Final result after the specified holding costs and weight loss.

The exact calculation sequence and treatment of partial months, periods beyond nine months and incomplete lot dates must be recorded by the team as explicit assumptions before implementation, because the BRD does not define those calculation details.

### 9.6 Compare holding with selling on the purchase day

The client wants each lot compared with the result that would have been obtained by selling on the purchase day at the yard price. The team will use the applicable market benchmark for that purchase date and document the calculation. Where the required purchase-day market data is unavailable, the case will be flagged and the agreed missing-date rule will be shown.

### 9.7 Lots without a lot code

The client has answered this open point: if the lot code is missing, match using the storage name and variety to the oldest stock. If the storage name or variety is missing, or more than one possible match remains, flag the record for review rather than forcing a match.

### 9.8 Stock still in storage

The BRD says lots still in storage should be valued at the latest yard price. This is a “should have” requirement. The team will show the latest available relevant yard price and the valuation date, and will identify any lot for which no suitable latest price is available.

## 10. Opening stock and unresolved client answers

The client has confirmed that no separate godown register is available beyond the supplied files. The team must therefore work with the available records and state its opening-stock assumption.

The opening stock at the start of the supplied ledger period cannot be verified from a separate register. The team will not invent an opening quantity. Any opening balance will be used only if it is supported by the supplied records; otherwise it will be marked as unknown and the impact on lot matching and stock analysis will be explained.

The client’s reply also contains several answers saying “not decided” and asking the team to choose the simplest sensible method. The reply is numbered under “BRD” (1–7) and “Monthly files” (1–6), but the exact original question text for every number is not included in the reply available to the team. Therefore:

- The SPOC will match each numbered reply with the exact question that was sent.
- The team will not guess what an unlabelled “not decided” answer refers to.
- Each team-selected rule will be written in the decision log with its reason and owner.
- A blank value will not be given one blanket default across all columns. The team will first identify which field the client’s blank-value answer refers to.
- The client has said certain monthly-file values should be treated as data errors and flagged. The exact fields must be confirmed from the original question before applying the rule.
- Any unclear case that cannot be handled safely will be flagged and raised with the mentor/client.

## 11. Dashboard and reports

### 11.1 Dashboard

The dashboard will be built in Streamlit for the partners. It will include:

- Purchase price paid compared with the relevant Guntur market price.
- Cold-storage results by lot and variety.
- Sales gross margin by month.
- Relevant volume summaries by variety, week and village.
- Clear date ranges, units, labels and filters.

The BRD states that partners use the dashboard on their phones. The design will therefore be checked on a phone-sized screen. The dashboard should open in under five seconds on an ordinary laptop. The team will test and record the load time on the agreed test setup; the exact test environment should be stated when reporting the result.

### 11.2 Findings report

The team will prepare a findings report of no more than six pages. Each finding must be traceable to a table or calculation. The report will explain what the year’s data shows, including purchase-price comparisons, sales margins and cold-storage results.

### 11.3 Data quality note

The data quality note will explain every data problem found, how it was handled and how many rows it affected. It will include row reconciliation and missing market data information.

## 12. Technology and project setup

The BRD and LogicVeda conditions specify the following tools:

| Tool | Planned use |
|---|---|
| Python 3.11 or later | Data loading, cleaning, validation and analysis |
| DuckDB over Parquet | Analytical database and storage |
| Polars or pandas | Reading and transforming source files; the team will select one consistent library |
| pandera or Great Expectations | Repeatable data validation checks; the team will select one |
| Streamlit | Dashboard |
| Docker | Reproducible run environment |
| GitHub Actions | Automated checks on pull requests |

Forecasting tools such as scikit-learn, statsmodels, LightGBM and MLflow are for Release 2.0 and are not required for this phase.

## 13. Privacy, security and working rules

These requirements come from Annexures A.4 and A.5 of the BRD:

- Farmer names and phone numbers must not appear in the dashboard, report, logs, screenshots, demo video or repository.
- Farmers must be identified only by codes in outputs.
- Raw client files must stay out of version control.
- Original files must never be edited by hand. Corrections must be written as code rules with reasons.
- The team will use one repository.
- All changes will go through reviewed pull requests.
- Each team member will commit their own work from their own account.
- Automated tests must run on every pull request, including a test for each validation rule and each measure.
- A decision log will be kept in the repository.

## 14. Team responsibilities

The client’s five project areas are kept unchanged. The work is assigned to the three active team members as follows:

| Project area | Owner | Responsibility |
|---|---|---|
| Area 1 – Data Loading | Rajdeep More | Load the twelve monthly files, record row counts and loading issues. |
| Area 2 – Data Validation | Rajdeep More | Check and standardise data, identify duplicates/errors, and record corrections or exclusions. |
| Area 3 – Market Data Collection | Saniya Inamul Rub | Collect public market prices and arrivals; record sources, download dates and missing days. |
| Area 4 – Database & Data Analysis | Saniya Inamul Rub | Prepare database tables, SQL measures and analysis, with documented calculation rules. |
| Area 5 – Dashboard & Reporting | Ganesh Nandane | Prepare the Streamlit dashboard and project reporting. |

**Team SPOC:** Saniya Inamul Rub will coordinate questions and communication with the client through the Team Workspace. All team members will review the design and support testing and the final walkthrough.

## 15. Testing and acceptance

The team will check the work against the BRD acceptance conditions:

1. Monthly row counts reconcile to the supplied files, and every excluded row has a reason.
2. Every rate is converted using the stated rate rule.
3. At least one cold-storage lot calculation can be worked out by hand and matches the program result.
4. Holding results by variety are shown using the rent, weight-loss and interest rules.
5. Running the pipeline twice on a clean machine gives the same tables, and row counts reconcile.
6. No farmer name or phone number appears outside the raw source files.
7. The client’s walkthrough on the test server passes.

The client will run five ordinary situations during the final walkthrough. These will not be shared beforehand. Each team member must be ready to explain and make a small change to the part they built.

The dashboard must also be checked for the phone screen and the under-five-second opening target described in the BRD.

## 16. Milestones and reporting

The BRD gives the following project sequence. Actual calendar dates depend on the internship start date.

| Target | Milestone |
|---|---|
| Day 3 | Team confirms it has read the BRD and sends the first list of questions. |
| Day 7 | Design document submitted; written client approval is required before work goes beyond the first slice. |
| Day 10 | First working slice on the test server: all twelve files loaded with reconciled counts, and one month of public prices joined. |
| Days 9–11 | If the client raises one change, the team replies within two working days with impact, effort and risk. |
| Day 14 | Data quality note and clean tables for all twelve months; public data for all markets. |
| Day 20 | All measures and the dashboard working on the test address. |
| Day 24 | User acceptance test; client tries the test server and sends findings. |
| Days 27–30 | Client walkthrough in the Team Workspace. |
| Last day of the month | Release 1.0 and submission. |

A short status update is due every Friday by 6 pm. It must state what was completed, what is planned, what is blocked and which questions are waiting for the client. Client queries go to Sravani Koneru through the Team Workspace.

## 17. Release deliverables

The BRD requires the following at release:

1. Tagged source code.
2. Dashboard address.
3. Run logs for all twelve months.
4. Data quality note.
5. Design document.
6. Findings report.
7. Release note.
8. Demo video of no more than eight minutes.

## 18. Decisions, assumptions and items to confirm

The table below separates the points confirmed by the client from the items that still need a team decision or question-to-answer mapping.

| Topic | Current position |
|---|---|
| Lot without a code | Client instruction: match by storage name and variety to the oldest stock. |
| Variety 341 | Client instruction: use Byadgi where Guntur publishes it; otherwise use Other. |
| Tallu sold to masala companies | Client instruction: compare with the minimum market price. |
| Missing market date | Client asks the team to assume the previous trading day and record it. |
| Opening stock | No separate godown register exists; use supplied files and document the opening-stock assumption. Do not invent an opening balance. |
| Missing/incorrect monthly-file values | Client has given some general directions to flag data errors and use a simple default for blanks, but the exact fields must first be matched to the original questions. |
| Grade grouping | Team must choose a sensible grouping and record it as an assumption. |
| Other “not decided” answers | Map each numbered reply to the original question before choosing and recording a rule. |
| Partial months, storage beyond nine months and exact cost calculation sequence | BRD does not specify all calculation details; team must document its chosen method before implementation. |
| Lots still in storage | BRD says these should be valued at the latest yard price. |

The shared decision log will use these fields:

`Decision ID | BRD area/question | Client reply | Team decision or assumption | Reason | Owner | Date | Status`

A team assumption must be labelled as an assumption. It must not be described as a client-approved rule unless the client has approved it.

## 19. Review and approval status

| Item | Status |
|---|---|
| Earlier design document Version 1.1 | Prepared |
| Client's written answers | Received by the team; some numbered answers still need to be matched to their original questions |
| This updated design draft | Prepared for team review |
| Team review | Pending |
| Mentor review | Pending |
| Upload `design.md` to the team repository | Pending |
| Send design document to client and record the date sent | Pending |
| Client approval / written OK | Pending |
| First working data slice | To be completed in line with the dashboard task |
| Work beyond the first data slice | Must remain paused until approval or written OK |

Before submission, the team will review the design, complete the question-to-answer mapping, confirm the remaining assumptions and check that the repository contains no raw client data or personal information. The SPOC will send the document to the client and record the date of submission and the response.

---

**Prepared by:** HarvestIQ Team 2  
**Document status:** Working draft for review and client approval  
