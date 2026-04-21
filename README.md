# AI-CAD Analysis: Differentiated Thresholds for TB Screening

Reproducible analysis for the manuscript *"Differentiated AI Threshold Scores for TB Screening"*.

All outputs below can be reproduced end-to-end from the shipped RDS.

## Repository contents

| File | Description |
|------|-------------|
| `02-ai-cad-analysis.qmd` | Main analysis — all manuscript tables and figures |
| `data/clean/all_data_clean.rds` | Cleaned, analysis-ready dataset |

## How to reproduce

1. Install R (≥ 4.2) and [Quarto](https://quarto.org).
2. Open `ai-cad-analysis.Rproj` in RStudio (or set your working directory to the repo root).
3. Render the analysis:
   ```r
   quarto::quarto_render("02-ai-cad-analysis.qmd")
   ```
   Output: `_output/02-ai-cad-analysis.html`

## Outputs

### Main figures

| Output | Description |
|--------|-------------|
| `Figure_1_score_distribution_yield` | qXR score distribution and TB yield by score bin — overall and by country |
| `Figure_2_diagnostic_performance` | Sensitivity and specificity across all thresholds by age group and sex |

### Main tables

| Output | Description |
|--------|-------------|
| `Table_1` | Participant characteristics |
| `Table_2` | TB yield by country, age group, and sex |
| `Table_3` | Sensitivity and specificity at key thresholds |
| `Table_4` | Impact analysis — testing efficiency under five screening strategies |
| `Table_4_by_country` | Country-level impact analysis |

### Appendix figures

| Output | Description |
|--------|-------------|
| `Figure_A1_yield_by_age_sex_country` | TB yield (%) by age group and sex, faceted by country |
| `Figure_A2_ROC_curves` | ROC curves overall and by country with AUC (95% CI) |

### Appendix tables

| Output | Description |
|--------|-------------|
| `Appendix_Table_A1` | Sensitivity analysis: age-stratified thresholds at six age cutoffs |
| `Appendix_Table_A2_yield_by_age_sex_country` | TB yield by country, age group, and sex |
| `Appendix_Table_A2b_yield_by_sex_country` | TB yield by country and sex |
| `Appendix_Table_A2c_yield_by_age_country` | TB yield by country and age group |

## Variable dictionary (`all_data_clean.rds`)

| Variable | Type | Description |
|----------|------|-------------|
| `org` | character | Organisation code (`icddrb`, `JHF`, `FIT`, `cidrz`) |
| `age` | numeric | Patient age in years |
| `sex` | factor | `Male` / `Female` |
| `cad_score` | numeric | qXR v3 AI-CAD score (0–1) |
| `ref_std` | character | Reference standard (`"Positive"` / `"Negative"`) |
| `xpert_binary` | numeric | 1 = Positive, 0 = Negative |
| `country_label` | character | Full country name (`Bangladesh`, `Nigeria`, `Viet Nam`, `Zambia`) |
| `age_cat` | factor | 10-year age category (15–19, 20–29, …, 60 or above) |
| `age_group` | character | `"Young"` (< 45) / `"Old"` (≥ 45) |
| `strat_group` | character | Age × sex stratification label (e.g. `Young_Female`) |
