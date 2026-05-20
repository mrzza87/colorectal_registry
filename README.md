# Colorectal Cancer Registry Analytics Portfolio

## Survival, Stage, Metastatic Presentation and Treatment Patterns Using SEER 2018-2020

This portfolio project presents a reproducible colorectal cancer registry analytics workflow using a case-listing export from the Surveillance, Epidemiology, and End Results (SEER) Research Data, 17 Registries, November 2022 submission. The analysis examines stage distribution, recorded metastatic presentation, treatment-recording patterns, overall survival, colorectal cancer-specific survival and adjusted registry associations.

The core interpretation logic is simple: **registry data does not provide the final explanation, but it can identify where to look harder.**

This project is framed as cancer surveillance and registry analytics, not as a causal treatment-effect study or direct clinical policy recommendation.

---

## Report scope

| Item | Specification |
|---|---|
| Dataset | SEER Research Data, 17 Registries, Nov 2022 submission; colorectal cancer case-listing export for diagnosis years 2018-2020 |
| Study population | Colorectal cancer case-record cohort; 108,759 case records and 105,971 unique patient identifiers |
| Analysis type | Retrospective cancer registry analytics report using population-based SEER case-listing data |
| Main outcomes | Stage distribution, recorded metastatic presentation, recorded treatment indicators, overall survival and colorectal cancer-specific survival |
| Reported models | Kaplan-Meier survival curves; adjusted Cox proportional hazards models; adjusted logistic regression models |
| Interpretation boundary | Registry intelligence for identifying where to look harder; not a causal treatment-effect study or direct clinical policy recommendation |

---

## Executive summary

The analytic dataset contained **108,759 colorectal cancer case records** diagnosed from 2018 to 2020, representing **105,971 unique patient identifiers**. The unit of analysis is therefore the case record, not the individual patient.

Advanced disease formed a substantial share of the registry cohort. **Stage IV accounted for 23,220 case records**, representing **21.35% of all case records** and **24.52% of known-stage records**. Recorded metastatic presentation was identified in **23,527 records**, representing **21.63% of all case records** and **22.56% of non-missing metastatic records**.

The strongest analytical signal was the survival separation by stage and recorded metastatic presentation. At 36 months, overall survival was **84.3% for Stage I**, **78.0% for Stage II**, **74.3% for Stage III** and **23.6% for Stage IV**. Colorectal cancer-specific survival showed a similar gradient, falling from **93.2% for Stage I** to **27.5% for Stage IV**. Cases with recorded metastatic presentation had 36-month overall survival of **23.5%**, compared with **76.2%** among cases without recorded metastasis.

Adjusted Cox models reinforced this pattern. Compared with Stage I, Stage IV was associated with substantially higher mortality hazard in the overall survival model (**HR 7.73, 95% CI 7.47 to 8.01**) and in the colorectal cancer-specific survival model (**HR 16.84, 95% CI 15.98 to 17.74**). These estimates are adjusted registry associations and should not be interpreted as causal effects.

---

## Research questions

| Research question | Analytical output |
|---|---|
| What is the demographic and clinical profile of the colorectal cancer case-record cohort? | Cohort profile, age, sex, race, tumour site, stage and treatment-recording tables |
| How common are Stage IV and recorded metastatic presentation? | Stage distribution, metastasis indicators and stage-by-metastasis checks |
| How do survival patterns differ by stage, recorded metastasis and tumour site? | Kaplan-Meier curves, survival estimates and log-rank tests |
| Which registry characteristics are associated with survival outcomes? | Adjusted Cox models for overall survival and colorectal cancer-specific survival |
| Which registry characteristics are associated with Stage IV, metastasis and recorded treatment indicators? | Adjusted logistic regression models for Stage IV, metastasis, chemotherapy and surgery |

---

## Methods overview

The workflow converted a SEER colorectal cancer case-listing export into a reproducible registry analytics evidence pack.

| Notebook | Purpose |
|---|---|
| `01_data_audit_and_cleaning.ipynb` | Raw export audit, variable checks, missingness review, recoding and processed analytic dataset creation |
| `02_descriptive_registry_profile.ipynb` | Registry profile, stage distribution, metastatic presentation, treatment indicators and descriptive figures |
| `03_survival_analysis.ipynb` | Kaplan-Meier survival estimates, log-rank tests and adjusted Cox proportional hazards models |
| `04_regression_models.ipynb` | Adjusted logistic regression models for Stage IV presentation, recorded metastasis and treatment-recording indicators |

The analysis used:

- descriptive counts and percentages;
- Kaplan-Meier survival curves;
- adjusted Cox proportional hazards models;
- adjusted logistic regression models;
- cluster-robust standard errors by patient ID where relevant, because some patient identifiers appeared in more than one case record.

---

## Selected findings

### 1. Registry profile

| Indicator | Finding |
|---|---:|
| Case records | 108,759 |
| Unique patient identifiers | 105,971 |
| Most common age group | 65-79 years: 38,928 records, 35.79% |
| Most common broad tumour site | Right-sided colon: 39,028 records, 35.88% |
| Stage IV | 23,220 records, 21.35% of all records |
| Recorded metastatic presentation | 23,527 records, 21.63% of all records |

### 2. Thirty-six-month survival by stage

| Stage group | Overall survival at 36 months | CRC-specific survival at 36 months |
|---|---:|---:|
| Stage I | 84.3% | 93.2% |
| Stage II | 78.0% | 87.3% |
| Stage III | 74.3% | 81.0% |
| Stage IV | 23.6% | 27.5% |

### 3. Selected adjusted Cox model findings

| Model | Term | Effect estimate |
|---|---|---:|
| Overall survival Cox model | Stage IV vs Stage I | HR 7.73, 95% CI 7.47 to 8.01 |
| Overall survival Cox model | Stage III vs Stage I | HR 1.68, 95% CI 1.62 to 1.74 |
| Overall survival Cox model | Age 80+ vs <50 | HR 4.22, 95% CI 4.05 to 4.39 |
| CRC-specific survival Cox model | Stage IV vs Stage I | HR 16.84, 95% CI 15.98 to 17.74 |
| CRC-specific survival Cox model | Stage III vs Stage I | HR 2.97, 95% CI 2.81 to 3.13 |
| CRC-specific survival Cox model | Age 80+ vs <50 | HR 3.18, 95% CI 3.03 to 3.33 |

### 4. Selected adjusted logistic regression findings

| Model | Term | Effect estimate |
|---|---|---:|
| Stage IV presentation | Grade IV vs Grade I | OR 4.66, 95% CI 3.63 to 5.96 |
| Stage IV presentation | Age 80+ vs <50 | OR 0.62, 95% CI 0.58 to 0.66 |
| Recorded chemotherapy | Stage III vs Stage I | OR 52.71, 95% CI 49.43 to 56.21 |
| Recorded chemotherapy | Stage IV vs Stage I | OR 37.54, 95% CI 35.10 to 40.16 |
| Recorded surgery | Stage III vs Stage I | OR 19.43, 95% CI 15.91 to 23.73 |
| Recorded surgery | Stage IV vs Stage I | OR 0.06, 95% CI 0.05 to 0.06 |

These model outputs are interpreted as adjusted registry associations, not causal estimates.

---

## Key figures

### Stage distribution at diagnosis

![Stage distribution at diagnosis](outputs/figures/02_stage_distribution.png)

### Recorded treatment indicators

![Recorded treatment indicators](outputs/figures/02_treatment_binary_profile.png)

### Colorectal cancer-specific survival by stage group

![CRC-specific survival by stage group](outputs/figures/03_km_crc_specific_survival_by_stage.png)

### Overall survival by recorded metastatic presentation

![Overall survival by recorded metastatic presentation](outputs/figures/03_km_overall_survival_by_metastatic_presentation.png)

### Adjusted Cox model for colorectal cancer-specific survival

![Adjusted Cox model for CRC-specific survival](outputs/figures/03_cox_crc_specific_survival_forest.png)

### Adjusted logistic model for recorded chemotherapy

![Adjusted logistic model for recorded chemotherapy](outputs/figures/04_recorded_chemotherapy_forest.png)

---

## Real-world translation

The main implication is surveillance-oriented. Stage at diagnosis and recorded metastatic presentation should be monitored as core registry outcomes because they identify where poorer observed survival is concentrated.

The findings do **not** prove pathway failure, treatment appropriateness or causal treatment benefit. Instead, they help prioritise where further review may be needed:

- late-stage presentation monitoring;
- recorded metastatic disease surveillance;
- high-risk survival subgroup identification;
- treatment-recording pattern review;
- registry data-quality checking;
- equity and access hypothesis generation.

This is the practical value of the project: **registry data can identify where to look harder.**

---

## Repository structure

```text
registry_analysis/
├── README.md
├── requirements.txt
├── data/
│   └── README.md
├── docs/
│   ├── seer_crc_registry_analytics_report.pdf
│   └── seer_crc_registry_analytics_report.docx
├── notebooks/
│   ├── 01_data_audit_and_cleaning.ipynb
│   ├── 02_descriptive_registry_profile.ipynb
│   ├── 03_survival_analysis.ipynb
│   └── 04_regression_models.ipynb
└── outputs/
    ├── figures/
    └── tables/
```

---

## Data access and governance

The raw and processed case-level SEER datasets are **not included** in this public repository. SEER Research Data are governed by data-use terms, and case-level files should not be redistributed through GitHub.

Expected local paths for users with authorised SEER access:

```text
data/raw/seer_crc_case_listing_17reg_2018_2020_raw_export_v02.csv
data/processed/crc_analysis_dataset.csv
```

Only aggregate tables, figures, notebooks and documentation are included in the public repository.

---

## Reproducibility

To reproduce the analysis locally after obtaining authorised SEER access:

```bash
# 1. Create virtual environment
python -m venv .venv
source .venv/bin/activate

# 2. Install dependencies
pip install -r requirements.txt

# 3. Run notebooks in order
jupyter notebook
```

Run order:

```text
01_data_audit_and_cleaning.ipynb
02_descriptive_registry_profile.ipynb
03_survival_analysis.ipynb
04_regression_models.ipynb
```

---

## Technical skills demonstrated

- Registry analytics and cohort construction
- Data cleaning and reproducible variable derivation
- Descriptive epidemiological reporting
- Kaplan-Meier survival analysis
- Cox proportional hazards modelling
- Logistic regression modelling
- Cluster-robust standard errors for repeated patient identifiers
- Report-ready tables and visualisation outputs
- GitHub-based reproducible portfolio documentation
- Data governance awareness for restricted case-level registry data

---

## Limitations

This analysis is based on a SEER case-listing export and should not be treated as a full clinical pathway dataset. The export does not include screening history, diagnostic delay, treatment intent, comorbidity, performance status, molecular subtype, treatment regimen or patient preference.

Treatment fields are registry-recorded indicators. Chemotherapy in particular may combine true non-treatment with unknown treatment status. Surgery and radiation fields also do not provide a full longitudinal treatment history.

The adjusted model outputs are observational associations. They should not be interpreted as causal treatment effects, policy impacts or cost-effectiveness estimates.

The findings are based on a United States SEER registry extract and should not be directly transferred to Singapore or another health system without local validation.

---

## Full report

The full formatted report is available in the `docs/` folder:

```text
docs/seer_crc_registry_analytics_report.pdf
docs/seer_crc_registry_analytics_report.docx
```

---

## References

1. Surveillance, Epidemiology, and End Results (SEER) Program. SEER*Stat Database: Incidence - SEER Research Data, 17 Registries, Nov 2022 Sub (2000-2020). National Cancer Institute, Division of Cancer Control and Population Sciences, Surveillance Research Program. Available at: https://seer.cancer.gov/data-software/documentation/seerstat/nov2022/
2. Surveillance, Epidemiology, and End Results (SEER) Program. Suggested citations for SEER databases and SEER*Stat software. National Cancer Institute. Available at: https://seer.cancer.gov/data/citation.html
3. Carneiro I, Howard N. Introduction to Epidemiology. 2nd edn. Maidenhead: Open University Press; 2011.
4. Kirkwood BR, Sterne JAC. Essentials of Medical Statistics. 2nd edn. Malden, MA: Blackwell Science; 2003.
5. Buse K, Mays N, Walt G. Making Health Policy. 2nd edn. Maidenhead: Open University Press; 2012.
6. Bowling A. Research Methods in Health: Investigating Health and Health Services. 5th edn. Maidenhead: Open University Press; 2023.
