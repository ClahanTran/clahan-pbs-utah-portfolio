# Passport Engagement and Donor Giving at PBS Utah

**Individual project work by Clahan Tran** | MSBA capstone (IS 6813) | R, tidymodels, Quarto

Two individual analyses of whether Passport streaming engagement helps anticipate donor behavior. **All data are synthetic**, supplied through a university course with PBS Utah as sponsor, and omitted from this repository.

| Analysis | Notebook | Report |
|---|---|---|
| Passport and next-year donor **retention** (exploratory) | [qmd](notebooks/individual_passport_retention_analysis.qmd) | [html](reports/individual_passport_retention_analysis.html) |
| Passport and reaching **\$1,200** next year (modeling) | [qmd](notebooks/passport_giving_1200_model.qmd) | [html](reports/passport_giving_1200_model.html) |

The notebooks answer different questions on different populations; their results are not comparable.

## Group approach to the business problem

Our group compared giving-history, solicitation and Passport features with statistical and tree-based models to develop a staff-reviewed prospect list. Sponsor feedback focused the application on current donors giving more than $0 but below $1,200, with a shortlist in the low hundreds. Those later group results are separate from my earlier individual analyses here.

## Business question and my contribution

Which constituents might reach $1,200 next year, and does Passport viewing help identify them? I:

- built annual analysis tables with join checks and row accounting;
- defined retention and \$1,200 outcomes with historical leakage controls;
- treated missing Passport records separately from zero viewing;
- compared a four-predictor giving-history logistic regression with the same model plus four Passport features, using chronological validation, a written final-evaluation plan, paired spouse-group bootstrap intervals and tie-aware top-K capture.

## Results

**Retention.** Across 160,588 donor-years, retention rose from 74.1% (no Passport record) and 75.2% (recorded) in FY2021 to 79.4% and 79.1% in FY2025. The groups differed by at most 1.1 percentage points, in changing directions.

**Reaching \$1,200.** There were 295 positives among 800,526 eligible constituent-years. PR AUC is `yardstick::pr_auc` (trapezoidal), not average precision. The no-skill precision reference is the event rate: 0.027% (validation) and 0.048% (final test).

| Evaluation | Model | PR AUC | ROC AUC | Brier | Captured in top 500 |
|---|---|---|---|---|---|
| Validation FY2024 (49 positives) | Benchmark | 0.122 | 0.945 | 0.000257 | 36.0 |
| | + Passport | 0.128 | 0.946 | 0.000258 | 36.0 |
| Final test FY2025 (88 positives) | Benchmark | 0.157 | 0.959 | 0.000444 | 49.2 |
| | + Passport | 0.161 | 0.958 | 0.000442 | 51.0 |

**Passport showed no demonstrated improvement.** Its final-test PR AUC was 0.004 higher (bootstrap interval -0.0069 to 0.015). Difference intervals for all three metrics included zero: the estimate is uncertain with only 88 positives. Both models ranked better than chance.

## Business value

A shortlist could focus limited research time on likely qualifiers. The lack of demonstrated benefit from Passport supports considering a simpler giving-history model. Staff time saved and additional donations generated were not measured.

## Challenges encountered

- **Alignment:** different populations, benchmarks and precision-recall metrics required reconciliation for fair group comparisons.
- **Definitions and missingness:** soft credits, missing Passport records and inferred historical existence required explicit rules. Sponsor feedback prompted further clarification.
- **Rare outcomes and convergence:** few qualifiers made comparisons uncertain; some group fits failed numerically and had to remain documented failures rather than performance results.

## Limitations

- **Synthetic data:** results say nothing about PBS Utah's actual donors.
- **Giving definition:** positive direct payments plus positive soft credits, following the course data dictionary. It is not a sponsor-approved recognized-cash definition, and 291 of 295 positives involve a soft credit.
- **Population:** my analysis includes zero-giving constituents whose existence is inferred from recorded activity. Its scores are not comparable with the later group's current-donor results.
- **Causality:** a ranking shows who looks likely to reach \$1,200, not that outreach or Passport causes giving. Passport is recorded for only 10.8% to 15.6% of eligible rows.

## Reproducing the reports

Obtain data through the course or sponsor. Put CSVs in one folder and set `PBS_UTAH_DATA_DIR`. Required filenames, each ending in `.csv`: `constituents_w_memberships`, `unite_payments`, `soft_credits`, `campaign_members`, `passport_viewing`, `team_approach_legacy_payments`. Exploration uses only the first, second and fifth. Render from the repository root:

```bash
export PBS_UTAH_DATA_DIR="/path/to/csv/folder"   # PowerShell: $env:PBS_UTAH_DATA_DIR = "C:/path"
quarto render notebooks/individual_passport_retention_analysis.qmd --output-dir ../reports
quarto render notebooks/passport_giving_1200_model.qmd --output-dir ../reports
```

Requires R, Quarto, `tidyverse`, `janitor`, `scales`, `tidymodels`, `knitr`, `rmarkdown`; tested with R 4.5.1 and Quarto 1.11.9. Modeling renders take about 8 minutes and reproduce fixed models, not a new untouched test.

## AI-use disclosure

The notebooks retain their original disclosures of Posit Assistant and ChatGPT/Codex use. Posit Assistant prepared the initial portfolio copies, including data-path changes, removal of record previews, rendering and output comparisons. This rubric revision uses ChatGPT/Codex for README editing, explanatory code comments and reproduction checks. No separate personal review of the portfolio preparation is documented.

## What I learned and interview talking points

1. **Match evaluation to the decision.** With about 0.04% positives, precision-recall metrics, top-K capture and uncertainty are more informative than accuracy.
2. **Protect historical comparisons.** Time-based splits, exclusion of extract-date fields and a written evaluation plan reduce leakage and selection bias.
3. **Learn from negative findings.** More data did not demonstrate a better model. Uncertainty and soft-credit dependence helped explain the finding's limits.
