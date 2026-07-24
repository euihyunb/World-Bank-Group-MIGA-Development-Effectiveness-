# World Bank Project Ratings Analysis

Analyzes IEG's public World Bank project performance ratings dataset (13,653
projects, 1974–2024) to understand what factors are associated with project
outcome ratings.

## Data
IEG World Bank Project Performance Ratings (Public, CC BY 4.0)
Source: https://ieg.worldbankgroup.org/ieg-data-world-bank-project-ratings-and-lessons

## Notebooks
- `01_data_exploration.ipynb` — data structure, rating scales, trends, and
  cross-tabs by FCS status and sector
- `02_rating_analysis.ipynb` — ordinal logistic regression of outcome ratings
- `03_lesson_text_mining.ipynb` — text analysis of qualitative lessons learned

## Key findings

### `01_data_exploration.ipynb` — Exploratory analysis
- Portfolio-wide satisfactory-or-better rate: 75.3%, consistently above that
  line since 2009
- FCS countries underperform non-FCS by ~7 points
- Sector effects are larger (26-point spread) and only partly explained by
  FCS concentration

### `02_rating_analysis.ipynb` — Regression analysis
- An ordinal logistic regression confirms FCS status, sector, region, and
  lending instrument each independently predict outcome ratings, controlling
  for the others
- Governance (-0.60) and Macroeconomics, Trade and Investment (-0.70) are the
  weakest-performing sectors after controlling for region and other factors
- All regions underperform East Asia and Pacific, with Western and Central
  Africa (-0.70) and Eastern and Southern Africa (-0.67) furthest behind;
  this pattern was masked in an earlier model run by inflated standard
  errors from unmerged duplicate category labels
- Program-for-Results (PforR) lending shows the strongest positive
  association with outcome ratings (+1.08) of any variable in the model
- Several categories required data cleaning before modeling: some Global
  Practice labels were mistagged duplicates of larger categories (verified
  against the World Bank's official 14 Global Practice list), and the MENA
  region required merging two naming conventions following a real World
  Bank regional reclassification (confirmed via news reporting and country
  composition)

### `03_lesson_text_mining.ipynb` — Text mining (lessons learned)

*About the Lesson field:* lessons come from IEG's validation of each
project's Implementation Completion Report (ICR). Project teams write
lessons into the ICR; IEG then selects, condenses, and edits a subset into
the final record analyzed here. The text reflects what IEG judged most
salient, not every lesson a team originally recorded.

- Recurring themes across 10,867 usable lessons center on project
  implementation and design, technical assistance, and capacity building
- Projects with low M&E Quality ratings are significantly more likely to
  have lessons explicitly mentioning monitoring or data issues (49% for
  Negligible vs. 41% for Substantial ratings, chi-square p<0.001), showing
  that quantitative ratings and qualitative lesson text capture related but
  distinct information
- Satisfactory and unsatisfactory projects largely share the same
  vocabulary, but policy conditionality themes ("prior actions", "political
  economy") appear somewhat more often in lessons from underperforming
  projects
- Lesson vocabulary differs sharply by sector: Governance and
  Macroeconomics/Trade and Investment lessons focus on policy process and
  political economy, while Social Protection & Jobs and Education lessons
  focus on concrete, measurable deliverables (cash transfers, learning
  outcomes). This qualitative divide mirrors the sectors' diverging
  regression outcomes, suggesting institutional reform work may be
  inherently harder to design and evaluate than service-delivery programs