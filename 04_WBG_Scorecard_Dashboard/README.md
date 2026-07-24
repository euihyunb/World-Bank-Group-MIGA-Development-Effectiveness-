# WBG Scorecard FY24: MIGA Results Analysis

Analyzes MIGA's FY24 performance against the World Bank Group Corporate
Scorecard, downloaded directly from the official Scorecard data portal,
and compares MIGA against WB and IFC on the same indicators.

## Data
Three WBG Results indicators downloaded from scorecard.worldbank.org
(electricity access, gender equality beneficiaries, total private capital
mobilized), filtered to MIGA plus WB/IFC comparison figures from the same
files. FY24 data, pulled July 2026.

## Notebooks
- `01_scorecard_analysis.ipynb` — achievement rates by breakdown, gender
  equality gap analysis, private capital reporting gap, and institutional
  comparison against WB and IFC

## Key findings

- MIGA leads the World Bank Group on electricity access (38.9% of FY24
  target achieved), ahead of IDA, WB, IFC, and IBRD
- MIGA's gender equality beneficiaries achievement is 0.4% of target, an
  order of magnitude below every other institution including IFC (24.6%),
  confirmed as a MIGA-specific gap rather than a WBG-wide pattern through
  direct institutional comparison
- Total private capital mobilized shows no Achieved data for any WBG
  institution, not just MIGA, indicating a shared reporting cycle
  (disclosed at mid-term review) rather than a MIGA-specific shortfall,
  a finding that only became clear after comparing against WB and IFC
- A data quality issue was identified and resolved during analysis: the
  gender equality file contained both "Total" and disability-inclusive
  "Yes" subpopulation rows for some institutions, which initially appeared
  as duplicate values before being correctly disentangled

## Possible extensions (not yet done)
- Female beneficiary share within the electricity access indicator, using
  the Female/Total breakdown already present in the data
- Correlation between electricity access and gender equality achievement
  rates across regions, to see whether infrastructure delivery and gender
  outcomes move together