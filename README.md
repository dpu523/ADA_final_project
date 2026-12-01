# Personal Health Care Provider and Past-year Lung Cancer Screening (BRFSS 2024)

## Project Description

This repository contains the R Markdown code, an analytic dataset, and the output for my ADA final project. The project uses the 2024 Behavioral Risk Factor Surveillance System (BRFSS) to look at adults who are eligible for lung cancer screening under the 2021 USPSTF guidelines (aged 50-79, at least 20 pack-years, and currently smoking or quit within 15 years).

- **Objective a:** Is having a personal health care provider associated with past-year low-dose CT (LDCT) lung cancer screening?
- **Objective b:** Does this association differ by health insurance status?

**Main results:** Among 25,474 eligible adults, 24.5% (weighted) were screened in the past year. After adjusting for confounders, adults with a personal provider had higher odds of screening (OR=3.60; 95% CI 2.36, 5.50; PR=2.93; 95% CI 2.01, 4.29). The interaction with insurance was not significant (p=0.105).

## Files Included

- `ada_project_analysis.Rmd`: R Markdown code for the full analysis, from the raw BRFSS file to the final tables and figures
- `ada_project_analysis.html`: Knitted report showing the code and all results
- `analytic_brfss2024.csv`: Analytic dataset (25,474 respondents) with the recoded variables and the survey design variables (see the variable list below)
- `output/`: Tables and figures made by the code
  - `flow_counts.csv`, `figure1_flow.png`: Number of respondents excluded at each step (Figure 1)
  - `figure_dag.png`: DAG used to choose confounders
  - `table1.docx`, `table1_for_slides.pptx`: Table 1 (characteristics by provider status)
  - `tables_2_3.docx`, `tables_for_slides.pptx`: Table 2 (main results), Table 3 (sensitivity analyses), and assumption checks
  - `figure_forest.png`: Forest plot of the odds ratios
- `README.md`: This file

**About the data:** BRFSS is public-use data from the CDC. The raw file is too large for GitHub (83 MB zipped, about 1 GB unzipped), so it is not included. It can be downloaded from https://www.cdc.gov/brfss/annual_data/annual_2024.html ("2024 BRFSS Data (SAS Transport Format)", file `LLCP2024XPT.zip`).

**Variables in `analytic_brfss2024.csv`:**

- `x_STATE`, `x_STSTR`, `x_PSU`, `x_LLCPWT`: State, sampling stratum, primary sampling unit, final survey weight
- `ldct`: Past-year LDCT screening (1 = yes, 0 = no). This is the outcome
- `prov`: Has a personal health care provider (Yes/No). This is the exposure
- `ins`: Health insurance (Insured/Uninsured). This is the effect modifier
- `age`, `agecat`, `sex`, `race`, `educ`, `income`, `marital`: Demographics
- `smk`, `packyrs`, `pkyr_cat`, `yrs_quit`: Smoking status, pack-years, pack-year group, years since quitting
- `copd`, `cancer`: Ever told they had COPD; ever told they had cancer (other than non-melanoma skin cancer)
- `checkup`, `costbar`: Routine checkup in the past year; could not see a doctor because of cost (descriptive only)

## What the Code Does

- Reads in the raw BRFSS 2024 file (only the variables needed)
- Recodes variables and checks them against CDC's calculated variables
- Applies the eligibility criteria and counts the exclusions at each step (Figure 1)
- Sets up the survey design (strata, PSU, weights)
- Makes Table 1 with weighted percentages and Rao-Scott chi-square tests
- Draws the DAG and checks the adjustment set
- Runs unadjusted and adjusted survey-weighted logistic regression (Objective a)
- Adds a provider-by-insurance interaction term and estimates stratum-specific ORs (Objective b)
- Checks the model assumptions (events per parameter, multicollinearity, influential observations)
- Runs sensitivity analyses (ages 50-64 only; prevalence ratios from Poisson regression)
- Exports the tables and figures to `output/` and saves the analytic dataset

## How to Run the Code

1. Download or clone this repository to your computer
2. Download `LLCP2024XPT.zip` from the CDC link above and put it in a folder called `data/raw/` inside the repository folder (do not unzip it)
3. Open `ada_project_analysis.Rmd` in RStudio
4. Make sure your working directory is set to the folder where the files are saved
5. Install the packages once: `install.packages(c("haven", "dplyr", "forcats", "survey", "gtsummary", "gt", "flextable", "car", "svydiags", "ggplot2", "dagitty", "ggdag"))`
6. Click **Knit** (this takes a few minutes)

Software: R 4.5.3, survey 4.5, gtsummary 2.6.1, ggdag 0.2.13, flextable 0.10.5.

## Acknowledgment

Claude was used to help write and debug the R code and to draft parts of the README. All analysis decisions, results, and interpretations were reviewed by the author.

## Author

- Name: Perla Dong
- Course: Advanced Data Analysis (ADA)
- Date: December 2026
