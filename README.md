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

### `03_Completed_Project_Deepdive/` — Individual completed project review

Reads actual ICR/PPAR documentation for three projects selected from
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
## Tools
Python (pandas, statsmodels, scikit-learn, matplotlib/seaborn), Jupyter
notebooks