# MIGA Guarantee Portfolio Performance Analysis

Analyzes MIGA's development outcome trends and self-evaluation completeness
using figures published in IEG's RAP reports, since no public project-level
dataset exists for MIGA guarantees.

## Data
No downloadable dataset exists for MIGA project-level evaluations (individual
Project Evaluation Reports contain proprietary commercial information).
Figures were manually transcribed from:
- IEG, *Results and Performance of the World Bank Group 2024*, Chapter 4
- IEG, *Results and Performance of the World Bank Group 2025: Concept Note*, Footnote 8

Each value's exact source is recorded in `data/miga_rap_facts.csv`.

## Notebooks
- `01_portfolio_trends.ipynb` — portfolio performance trends by subgroup,
  deep-dive factor analysis, and self-evaluation submission rates

## Key findings

- The portfolio-wide satisfactory-or-better rate held roughly flat (69% to
  68%) between FY13-18 and FY18-23, masking sharp declines within IDA/Blend
  and Sub-Saharan Africa (both falling from the mid-70s to 50%)
- A 26-project deep dive found cost overruns/delays as the most common
  performance factor (46% of projects, usually negative), followed by
  project company quality (31%, usually positive) and legal/regulatory risk
  (27%, usually positive)
- Legal/regulatory risk being usually positive rather than negative is
  notable given MIGA's core mission as a political risk insurer
- Self-evaluation submission rates (68% for FY22, 53% for FY23, 0% for FY24)
  fall well short of the 100% completion IEG's methodology requires, though
  each cohort had a different amount of time to mature by the observation
  date, so this should be read as a persistent completion lag rather than a
  clean year-over-year collapse