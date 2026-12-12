# Passport Engagement and Donor Giving at PBS Utah

**Individual project work by Clahan Tran** | MSBA capstone (IS 6813) | R, tidymodels, Quarto

Two individual analyses of whether PBS Utah's Passport streaming engagement helps staff anticipate donor behavior. **All data are synthetic**, supplied through a university capstone course with PBS Utah as sponsor, and are intentionally not included here.

| Analysis | Notebook | Report |
|---|---|---|
| Passport and next-year donor **retention** (exploratory) | [qmd](notebooks/individual_passport_retention_analysis.qmd) | [html](reports/individual_passport_retention_analysis.html) |
| Passport and reaching **\$1,200** next year (modeling) | [qmd](notebooks/passport_giving_1200_model.qmd) | [html](reports/passport_giving_1200_model.html) |

The notebooks answer different questions on different populations; their results are not comparable.

## Business question and my contribution

Which constituents are likely to become major donors, and does Passport viewing add useful signal? The intended use is a ranked list for staff review. I:

- built donor-year and constituent-year tables from several raw tables, with join checks and row accounting;
- defined the retention outcome and the \$1,200 target, with leakage controls (information dated by the feature year's end, no extract-date snapshot fields, chronological splits);
- kept a missing Passport record as its own state rather than zero viewing;
- fit two fixed logistic regressions (a four-predictor giving-history benchmark, and the same plus four Passport features), compared them on FY2024, wrote an evaluation plan, then scored FY2025 once, with a paired bootstrap and tie-aware top-K capture.

## Results

**Retention.** Across 160,588 donor-years, retention rose from 74.1% (no Passport record) and 75.2% (recorded) in FY2021 to 79.4% and 79.1% in FY2025. The groups differed by at most 1.1 percentage points, in changing directions.

**Reaching \$1,200.** There were 295 positives among 800,526 eligible constituent-years. PR AUC is `yardstick::pr_auc` (trapezoidal), not average precision. The no-skill precision reference is the event rate: 0.027% (validation) and 0.048% (final test).

| Evaluation | Model | PR AUC | ROC AUC | Brier | Captured in top 500 |
|---|---|---|---|---|---|
| Validation FY2024 (49 positives) | Benchmark | 0.122 | 0.945 | 0.000257 | 36.0 |
| | + Passport | 0.128 | 0.946 | 0.000258 | 36.0 |
| Final test FY2025 (88 positives) | Benchmark | 0.157 | 0.959 | 0.000444 | 49.2 |
| | + Passport | 0.161 | 0.958 | 0.000442 | 51.0 |

**Passport showed no demonstrated improvement.** On the final test, PR AUC was 0.004 higher with Passport (bootstrap interval -0.0069 to 0.015), and the bootstrap intervals for the PR AUC, ROC AUC and Brier differences all included zero. The estimate is uncertain with only 88 final-test positives. Both models rank far better than chance.

## Limitations

- **Synthetic data:** results say nothing about PBS Utah's actual donors.
- **Giving definition:** positive direct payments plus positive soft credits, following the course data dictionary. It is not a sponsor-approved recognized-cash definition, and 291 of 295 positives involve a soft credit.
- **Population:** this analysis includes zero-giving constituents whose existence is inferred from recorded activity. The group later refined its population after sponsor feedback; that separate work is excluded and not comparable.
- **Causality:** a ranking shows who looks likely to reach \$1,200, not that outreach or Passport causes giving. Passport is recorded for only 10.8% to 15.6% of eligible rows.

## Reproducing the reports

Access to the data is through the course or sponsor. Put the CSV files in one folder, set `PBS_UTAH_DATA_DIR` to it, and render from the repository root. The modeling notebook reads `constituents_w_memberships`, `unite_payments`, `soft_credits`, `campaign_members`, `passport_viewing` and `team_approach_legacy_payments`; the exploratory notebook reads only the first, second and fifth.

```bash
export PBS_UTAH_DATA_DIR="/path/to/csv/folder"   # PowerShell: $env:PBS_UTAH_DATA_DIR = "C:/path"
quarto render notebooks/individual_passport_retention_analysis.qmd --output-dir ../reports
quarto render notebooks/passport_giving_1200_model.qmd --output-dir ../reports
```

Needs R, Quarto and `tidyverse`, `janitor`, `scales`, `tidymodels`, `knitr`, `rmarkdown` (rendered with R 4.5.1, Quarto 1.11.9). Rendering the modeling notebook (about 8 minutes) refits the same fixed models; it reproduces the existing evaluation and is not a new untouched test.

## AI-use disclosure

The original notebooks disclose Posit Assistant for coding, and for the modeling notebook also ChatGPT/Codex for planning, prompt development, troubleshooting guidance and review. Posit Assistant also prepared this portfolio (copy-editing, data paths, removing record previews, rendering, and an automated comparison with the originals). No separate personal review of that preparation is documented.

## Interview talking points

1. **Rare outcomes.** With about 0.04% positives, accuracy is uninformative, so I fixed PR AUC, ROC AUC, Brier score and top-K capture in advance and used a bootstrap to show the noise.
2. **Leakage and a one-time test.** I excluded extract-date fields, split by time, and wrote the evaluation plan before scoring FY2025 once.
3. **Reporting a null result.** I reported a small observed difference with uncertainty rather than an improvement, and showed that most positives depend on soft credits.
