# World Bank Group Development Effectiveness: A Portfolio Analysis

Four independent projects exploring how development effectiveness is
measured and evaluated across the World Bank Group, built to demonstrate
quantitative and qualitative evaluation methods, from portfolio-wide
statistics down to individual project cases.

## Related Work

This portfolio's Corporate Scorecard analysis (Project 4 below) is
paired with a companion project,
[WBG_Corporate_Scorecard_PowerBI](https://github.com/euihyunb/WBG_Corporate_Scorecard_PowerBI):
an interactive Power BI dashboard built on live World Bank Data360 API
data, extending the same institutional benchmarking to country-level
context and gender-equity indicators.

## Why Four projects

Project-level evaluation data for MIGA specifically isn't public (individual
Project Evaluation Reports contain proprietary commercial information). This
collection works outward from what is public: raw project-level data from
the World Bank's own IEG ratings dataset, aggregated portfolio statistics
from MIGA's published RAP chapters, and individual completed project
documentation. Together they approximate the kind of evaluation work a MIGA
Evaluation Analyst role would face, using the closest public equivalents
available.

## Folder structure
```wbg-development-effectiveness/
├── README.md
├── 01_WB_project_ratings/
│ ├── data/
│ │ ├── IEG_ICRR-PPAR_Ratings_2026-06-24_Data_.csv
│ │ └── cleaned_ratings.csv
│ ├── notebooks/
│ │ ├── 01_data_exploration.ipynb
│ │ ├── 02_rating_analysis.ipynb
│ │ └── 03_lesson_text_mining.ipynb
│ └── README.md
├── 02_MIGA_portfolio_RAP/
│ ├── data/
│ │ └── miga_rap_facts.csv
│ ├── notebooks/
│ │ └── 01_portfolio_trends.ipynb
│ └── README.md
├──03_Completed_Project_Deepdive/
│ ├── data/
│ ├── notebooks/
│ │ └── 01_case_reviews.ipynb
│ └── README.md 
├──04_WBG_Scorecard_Dashboard/
│ ├── data/
│ │ └──CSC_RES_ELC_ACCS.xlsx
│ │ └──CSC_RES_GEN_EQU_BENE.xlsx
│ │ └──CSC_RES_PRIV_CAP_MOBL.xlsx
│ ├── notebooks/
│ │ └── 01_scorecard_analysis.ipynb
│ └── README.md 
```

## Project 1: `01_WB_project_ratings/` — World Bank raw project-level data

Uses IEG's public World Bank Project Performance Ratings dataset (13,653
projects, 1974–2024, CC BY 4.0) to explore what predicts project outcomes
and what qualitative lessons reveal.

- **`01_data_exploration.ipynb`**: Loads and inspects the dataset, decodes
  the six-point and four-point IEG rating scales, checks missing data
  patterns, and analyzes trends over time and by FCS status and sector.
  Finds a portfolio-wide satisfactory-or-better rate of 75.3%, consistently
  above that line since 2009, with FCS countries underperforming non-FCS by
  about 7 points and sector effects spanning a 26-point range.
- **`02_rating_analysis.ipynb`**: Fits an ordinal logistic regression of
  outcome ratings on FCS status, sector, region, lending instrument, and
  approval year. Required resolving data quality issues first: some Global
  Practice labels were mistagged duplicates of larger categories (verified
  against the World Bank's official 14 Global Practice list) and the MENA
  region required merging two naming conventions following a real World
  Bank regional reclassification (confirmed via news reporting and country
  composition). After cleaning, the model shows Governance and
  Macroeconomics/Trade as the weakest sectors, every region underperforming
  East Asia and Pacific, and Program-for-Results lending as the strongest
  positive predictor in the model.
- **`03_lesson_text_mining.ipynb`**: Mines the qualitative `Lesson` field
  (IEG's condensed selection of lessons from each project's Implementation
  Completion Report) for recurring themes. Finds that low M&E Quality
  ratings are significantly more likely to co-occur with lessons explicitly
  mentioning monitoring or data issues (49% vs. 41%, p<0.001), and that
  lesson vocabulary differs sharply by sector: Governance and Macro/Trade
  center on policy process and political economy, while Social Protection &
  Jobs and Education center on concrete, measurable deliverables.

## Project 2: `02_MIGA_portfolio_RAP/` — MIGA portfolio-level analysis

Since no project-level MIGA dataset is public, this project manually
transcribes and analyzes figures published in IEG's RAP reports.

- **`01_portfolio_trends.ipynb`**: Analyzes MIGA guarantee portfolio
  performance using data hand-extracted from IEG's RAP 2024 chapter and RAP
  2025 Concept Note (with source locations recorded for every figure). Finds
  that a roughly flat overall satisfactory-or-better rate (69% to 68%,
  FY13-18 to FY18-23) masks sharp underlying declines in IDA/Blend and
  Sub-Saharan Africa (both falling from the mid-70s to 50%). A 26-project
  deep dive identifies cost overruns/delays as the most common
  performance-hurting factor and legal/regulatory risk as usually a positive
  factor, consistent with MIGA's core role as a political risk insurer.
  Also examines MIGA's self-evaluation submission rates (68% for FY22, 53%
  for FY23, 0% for FY24), concluding this reflects a persistent completion
  lag relative to IEG's 100% requirement rather than a clean collapse, since
  each cohort had different amounts of time to mature.

## Project 3: `03_Completed_Project_Deepdive/` — Individual completed project review

- Reads actual ICR/PPAR documentation for three projects selected from
Project 1's regression results, to see what the statistical patterns look
like as documented, individual cases. Finds a Governance project matching
the regression's weak-sector signal (Iraq, Highly Unsatisfactory, driven by
overambitious design and an M&E breakdown), a Governance counterexample
from an equally fragile country that succeeded through narrow, verifiable
scope (Afghanistan, Satisfactory), and a PforR-vs-IPF comparison within the
same sector that illustrates why PforR shows the strongest positive
regression coefficient: tying disbursement to independently verified
results builds in a verification discipline that traditional input-based
financing has to construct separately, at real cost and without guaranteed
benefit (Ethiopia PforR, Satisfactory vs. Cameroon IPF, Unsatisfactory).
See its own README for full findings.

## Project 4: `04_WBG_Scorecard_Dashboard/` — WBG Scorecard FY24 institutional comparison

- Uses data downloaded directly from the official WBG Scorecard portal to
analyze MIGA's FY24 performance against electricity access, gender
equality, and private capital mobilization targets, benchmarked against WB
and IFC on the same indicators. Finds MIGA leading the Group on electricity
access, but lagging an order of magnitude behind every other institution on
gender equality, a MIGA-specific gap rather than a Group-wide pattern. Also
finds that private capital mobilized has no reported results for any WBG
institution yet, reflecting a shared reporting cycle rather than a MIGA
shortfall. See its own README for full findings.

This notebook uses data manually downloaded from the Scorecard
  portal as a static snapshot. A companion project,
  [WBG_Corporate_Scorecard_PowerBI](https://github.com/euihyunb/WBG_Corporate_Scorecard_PowerBI),
  builds a live data pipeline against the underlying Data360 API and
  presents the same benchmarking as an interactive Power BI
  dashboard, extended with country-level and gender-equity views.
## Tools
Python (pandas, statsmodels, scikit-learn, matplotlib/seaborn), Jupyter
notebooks