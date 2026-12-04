# AI-CAD Analysis: Differentiated Thresholds for TB Screening

Analysis code for the manuscript *"Differentiated AI score thresholds for TB screening using chest X-rays in Bangladesh, Nigeria, Viet Nam, and Zambia"*.

All tables and figures can be reproduced from the dataset in `data/clean/`.

## Repository contents

| File | Description |
|------|-------------|
| `02-ai-cad-analysis.qmd` | Main analysis: Tables 1–3, Figures 1–2, Supplementary Tables S2–S4 |
| `03-validation.qmd` | Bootstrap and leave-one-country-out analyses: Table 3 with 95% CIs, Supplementary Tables S5–S6 |
| `data/clean/all_data_clean.rds` | Analysis dataset |

## How to reproduce

1. Install R (≥ 4.2) and [Quarto](https://quarto.org).
2. Open `ai-cad-analysis.Rproj` in RStudio (or set your working directory to the repo root). `renv::restore()` installs the package versions in `renv.lock`.
3. Render the analyses:
   ```r
   quarto::quarto_render("02-ai-cad-analysis.qmd")
   quarto::quarto_render("03-validation.qmd")
   ```
   Reports are written to `_output/`, tables and figures to `output/`.

## Outputs

### Main figures

| Output | Description |
|--------|-------------|
| `Figure_1_score_distribution_yield` | qXR score distribution and TB yield by score band, overall and by country |
| `Figure_2_diagnostic_performance` | Sensitivity and specificity across thresholds by sex and age group |

### Main tables

| Output | Description |
|--------|-------------|
| `Table_1` | Participant characteristics |
| `Table_2_sensitivity_specificity` | Sensitivity and specificity at thresholds 0.1 to 0.9, overall and by country |
| `Table_3_impact_analysis_CI` | Impact analysis of five screening strategies, with bootstrap 95% CIs (`03`) |

### Supplementary tables

| Output | Description |
|--------|-------------|
| `Supp_Table_S2_bins_distribution` | Participants and TB yield by qXR score range |
| `Supp_Table_S3_impact_by_country` | Impact analysis by country |
| `Supp_Table_S4_age_cutoff_sensitivity` | Age-stratified thresholds at alternative age cut-offs |
| `Supp_Table_S5_threshold_bootstrap_CI` | Selected thresholds with bootstrap 95% CIs (`03`) |
| `Supp_Table_S6_leave_one_country_out` | Leave-one-country-out evaluation (`03`) |

`02-ai-cad-analysis.qmd` also produces additional tables and figures that are not in the manuscript (TB yield by country, age group and sex; male/female threshold heatmaps; ROC curves).

## Variable dictionary (`all_data_clean.rds`)

| Variable | Type | Description |
|----------|------|-------------|
| `country` | character | Country |
| `org` | character | Organisation code (`icddrb`, `JHF`, `FIT`, `cidrz`) |
| `country_label` | character | Country name (`Bangladesh`, `Nigeria`, `Viet Nam`, `Zambia`) |
| `age` | numeric | Age in years |
| `sex` | factor | `Male` / `Female` |
| `qxr`, `cad_score` | numeric | qXR abnormality score (0–1) |
| `xpert` | factor | Xpert result (`Positive` / `Negative`; Trace counted as positive) |
| `ref_std` | character | Reference standard (`"Positive"` / `"Negative"`) |
| `xpert_binary` | numeric | 1 = Positive, 0 = Negative |
| `age_cat` | factor | 10-year age category |
| `age_group` | character | `"Young"` (15–44) / `"Old"` (≥ 45) |
| `strat_group` | character | Age group × sex (e.g. `Young_Female`) |
