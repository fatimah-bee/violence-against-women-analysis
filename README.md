# Demographic and Socioeconomic Factors Associated with Acceptance of Wife-Beating

## Project Overview

This project examines how reported acceptance of wife-beating varies across education, employment, age and gender using historical survey data from 70 countries.

## Dataset

- Source: [Violence Against Women and Girls - Kaggle](https://www.kaggle.com/datasets/andrewmvd/violence-against-women-and-girls/data)
- Survey period: 2000–2018
- Total observations: 12,600
- Primary outcome observations: 2,100
- Primary outcome data coverage: 89.95%

## Methodology

- Data cleaning and validation
- Exploratory data analysis
- Matched country-level comparisons
- Friedman and Wilcoxon signed-rank tests
- Holm correction for multiple comparisons
- Effect size analysis
- Data visualisation

## Key Findings

- Education showed the most consistent pattern, with an average difference of 23.16 percentage points between the no-education and higher-education groups across 66 countries.
- Acceptance was higher among subgroups employed for kind than those employed for cash or unemployed.
- Female subgroup averages were 36.83%, compared with 29.03% among matched male subgroups.
- Age differences were statistically significant but relatively small.

## Selected Visualisations

### Education

![Education](portfolio_outputs/01_education_acceptance.png)

### Age and Gender

![Age and Gender](portfolio_outputs/04_age_gender_acceptance.png)

### Statistical Effect Sizes

![Effect Sizes](portfolio_outputs/08_friedman_effect_sizes.png)

## Limitations

The dataset contains aggregated subgroup percentages rather than individual survey responses. Survey weights and respondent sample sizes are unavailable.

The findings describe statistical associations, not causal relationships, national prevalence estimates or actual occurrences of domestic violence.

## Tools Used

Python, Pandas, NumPy, SciPy, Statsmodels, Matplotlib, OpenPyXL and Google Colab.
