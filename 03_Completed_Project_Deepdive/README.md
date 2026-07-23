# Case Reviews: Reading Behind the Regression

Reads actual World Bank project documentation (ICR/PPAR) for individual
cases to see what the statistical patterns found in
`01_WB_porject_ratings/02_rating_analysis.ipynb` look like in practice,
the kind of close reading a MIGA Evaluation Analyst role would apply to
individual Project Evaluation Reports.

## Data
No separate dataset; project candidates are selected from
`01_WB_porject_ratings/data/cleaned_ratings.csv`, and individual project
documents are read directly from their public World Bank document URLs.

## Notebooks
- `01_case_reviews.ipynb` — three case reviews connecting regression
  findings to individual project narratives

## Key findings

**Case 1: Iraq PFM Oversight & Accountability (P170704), Highly
Unsatisfactory.** Matches the regression's Governance signal directly.
Nearly every planned output failed (only 4.3 percent of the approved
USD 12.5 million was disbursed), driven by overambitious design for the
institutional capacity available, a fragmented federal/regional
implementation structure, an unstable security environment, and a complete
breakdown in M&E (no M&E specialist was ever hired). This sits in the
extreme tail even relative to Governance's already weak sector-wide norm
(2.0 percent of all Governance projects, and 1.2 percent of Governance
projects in FCS countries specifically, are rated this low).

**Case 2: Afghanistan Fiscal Stability Facility (P168274), Satisfactory.**
A useful counterexample from the same weak sector and a similarly fragile
country. Success came from a narrow, three-month, single-purpose
operation with three externally verifiable disbursement conditions, rather
than the broad institutional reform attempted in the Iraq case. M&E
Quality was rated Substantial, not Negligible. This suggests Governance's
weak average partly reflects the difficulty of broad institutional reform
specifically, not fragility or the sector label alone.

**Case 3: PforR vs. IPF in Health, Nutrition & Population.** Ethiopia's
Health SDG Program-for-Results (Satisfactory) tied disbursement to
independently verified results (DLIs) that were designed to be within
government control, achievable, and measurable; nearly all targets were
exceeded, and a narrow technical gap (civil registration systems) was
handled through a small added IPF component rather than forcing it into
the results-based structure. Cameroon's Health System Performance
Reinforcement Project (IPF, Unsatisfactory) disbursed only 79 percent of
committed funds, spent a third of its budget on a verification mechanism
that ran 67 percent over budget, and relied on a verification approach
that the project's own cited impact evaluation found added no
statistically significant benefit over simply providing more financing.
This illustrates the mechanism behind the regression's finding that PforR
has the strongest positive effect (+1.08) and IPF a smaller negative one
(-0.28): tying funds to verified results builds in a verification
discipline that input-based financing has to construct separately, at
real cost and with no guarantee of added value.