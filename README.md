# World Bank Group Development Effectiveness: A Portfolio Analysis

Three angles on how development effectiveness is measured and evaluated
across the World Bank Group, built as an independent project to explore
quantitative and qualitative evaluation methods, from portfolio-wide
statistics down to individual project cases.

## Why three angles

Project-level evaluation data for MIGA specifically isn't public (individual
Project Evaluation Reports contain proprietary commercial information). This
project instead works outward from what is public: raw project-level data
from the World Bank's IEG ratings dataset, aggregated portfolio statistics
from MIGA's own RAP chapters, and (where available) individual completed
project documentation. Together they cover the same kind of questions a
MIGA Evaluation Analyst role would face, using the closest public
equivalents available.

## Projects

### `01-wb-project-ratings/` — World Bank raw project-level data
Explores 13,653 IEG-rated World Bank projects (1974–2024): what predicts
outcome ratings (FCS status, sector, region, lending instrument), and what
lessons learned reveal qualitatively, including a statistically significant
link between low M&E quality ratings and lessons that explicitly mention
monitoring/data issues. See its own README for full findings.

### `02-miga-portfolio-rap/` — MIGA portfolio-level analysis
*In progress.* Uses IEG's published RAP (Results and Performance of the World
Bank Group) chapters on MIGA to analyze guarantee portfolio performance
trends, since individual MIGA project evaluations aren't public.

### `03-completed-project-deepdive/` — Individual completed project review
*Planned.* Qualitative review of individual completed project documentation
(ICR/PPAR) to complement the portfolio-level statistics above with
case-level detail.

## Tools
Python (pandas, statsmodels, scikit-learn, matplotlib/seaborn), Jupyter
notebooks