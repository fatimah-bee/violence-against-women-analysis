# Demographic and Socioeconomic Factors Associated with Acceptance of Violence Against Women

## 1. Project Overview

Attitudes towards domestic violence may differ across social, demographic and economic circumstances. This project examines these differences using historical survey data from 70 countries.

The analysis focuses on education, age, employment and gender, with additional attention to cross-country differences and data availability.

Rather than relying solely on descriptive statistics, the project uses matched country-level comparisons, statistical hypothesis testing and effect-size measures to examine the consistency and magnitude of the observed differences.

## 2. Research Questions

- How does reported acceptance of wife-beating vary across education levels?
- Are there differences across employment categories?
- Does acceptance differ across age groups?
- Do female and male subgroups report different levels of acceptance?
- Do age-related differences vary by gender?
- How consistent are these patterns across countries?

## 3. Dataset

**Source:** [Violence Against Women and Girls — Kaggle](https://www.kaggle.com/datasets/andrewmvd/violence-against-women-and-girls/data)

| Dataset characteristic | Details |
|---|---:|
| Countries | 70 |
| Survey period | 2000–2018 |
| Total observations | 12,600 |
| Variables | 8 |
| Demographic dimensions | 5 |
| Survey indicators | 6 |
| Missing values | 1,413 |
| Overall data coverage | 88.79% |
| Primary outcome observations | 2,100 |
| Available primary outcome observations | 1,889 |
| Primary outcome data coverage | 89.95% |

The dataset contains aggregated survey percentages rather than individual respondent records.

### Data Dictionary

| Variable | Description |
|---|---|
| RecordID | Record identifier in the source dataset |
| Country | Country in which the survey was conducted |
| Gender | Female or male subgroup |
| Demographics Question | Demographic dimension |
| Demographics Response | Category within the demographic dimension |
| Question | Survey indicator |
| Survey Year | Year of the survey |
| Value | Percentage of respondents within a subgroup who considered wife-beating justified |

### Primary Outcome

The main analysis focuses on the survey indicator:

> "... for at least one specific reason"

Using this indicator provides a consistent outcome for demographic and socioeconomic comparisons.

The five individual survey circumstances are examined separately.

## 4. Analytical Workflow

### Part 1 — Data Cleaning and Validation

- Inspected dataset structure and variable types.
- Standardised column values and category labels.
- Checked for duplicate observations.
- Converted survey years and percentages into appropriate formats.
- Validated percentage ranges.
- Examined missing values.
- Preserved missing observations rather than replacing them with zero.
- Exported the cleaned dataset in Excel format.

### Part 2 — Exploratory Data Analysis

Explored the distribution of acceptance percentages, differences across survey scenarios, demographic patterns and cross-country variation.

Data coverage was also examined to identify potential limitations arising from missing observations.

### Part 3 — Focused Analysis

Narrowed the dataset to the primary outcome and examined differences across education, age, employment, gender and country.

### Part 4 — Statistical Analysis

Matched comparable subgroup observations and constructed country-level summary profiles.

This approach reduces the influence of repeated subgroup observations within the same country and improves the comparability of demographic categories.

### Part 5 — Final Visualisations and Interpretation

Produced nine visualisations, statistical summary tables and supporting Excel and CSV outputs.

The findings were interpreted alongside their statistical significance, effect sizes and methodological limitations.

## 5. Statistical Methodology

| Method | Purpose |
|---|---|
| Friedman test | Compare matched education, age and employment categories |
| Wilcoxon signed-rank test | Compare matched female and male country profiles |
| Pairwise Wilcoxon tests | Identify differences between specific demographic categories |
| Holm correction | Adjust p-values for multiple comparisons |
| Kendall's W | Measure agreement in category rankings across countries |
| Matched rank-biserial correlation | Measure the effect size of paired comparisons |
| Exploratory sign test | Examine the consistency of the education gap |

A significance threshold of p < 0.05 was applied.

Statistical significance was considered alongside effect size and the magnitude of percentage-point differences.

## 6. Statistical Results

| Variable | Countries | Statistical test | Adjusted p-value | Effect size |
|---|---:|---|---:|---:|
| Education | 66 | Friedman | 5.283e-32 | 0.7646 |
| Age | 70 | Friedman | 6.102e-06 | 0.1814 |
| Employment | 68 | Friedman | 1.920e-13 | 0.4468 |
| Gender | 58 | Wilcoxon signed-rank | 2.096e-05 | 0.6423 |

All four comparisons were statistically significant after Holm correction.

Education had the highest Kendall's W among the three Friedman tests, followed by employment and age.

The gender effect size uses matched rank-biserial correlation and should not be directly compared with Kendall's W.

## 7. Key Findings

### 7.1 Education

![Education and acceptance](01_education_acceptance.png)

| Education level | Mean acceptance |
|---|---:|
| No education | 40.46% |
| Primary | 38.15% |
| Secondary | 31.09% |
| Higher | 17.30% |

Education showed the most consistent pattern across the countries examined.

The average difference between subgroups with no education and those with higher education was 23.16 percentage points.

All six pairwise education comparisons remained statistically significant after Holm correction.

This finding raises questions about educational access, awareness of individual rights and exposure to different social perspectives. However, the analysis does not establish a causal relationship between education and attitudes towards domestic violence.

### 7.2 Employment

![Employment and acceptance](02_employment_acceptance.png)

| Employment category | Mean acceptance |
|---|---:|
| Employed for cash | 32.63% |
| Employed for kind | 40.27% |
| Unemployed | 33.72% |

Subgroups employed for non-cash compensation reported the highest mean acceptance.

Post-hoc comparisons showed that this group differed significantly from both the cash-employed and unemployed groups.

However, the difference between cash-employed and unemployed subgroups was not statistically significant.

The findings suggest that employment status alone may provide an incomplete picture of socioeconomic circumstances.

### 7.3 Age

![Age and acceptance](03_age_acceptance.png)

| Age group | Mean acceptance |
|---|---:|
| 15–24 | 35.68% |
| 25–34 | 33.10% |
| 35–49 | 32.21% |

The youngest age group reported the highest average acceptance.

Although differences across age groups were statistically significant, the average difference between the youngest and oldest groups was only 3.47 percentage points.

This illustrates the distinction between statistical significance and practical significance.

### 7.4 Age and Gender

![Age and gender](04_age_gender_acceptance.png)

| Age group | Female | Male | Gender gap |
|---|---:|---:|---:|
| 15–24 | 38.72% | 33.51% | 5.21 pp |
| 25–34 | 37.34% | 27.99% | 9.36 pp |
| 35–49 | 37.38% | 25.27% | 12.10 pp |

Female subgroup averages remained relatively stable across age categories, while male subgroup averages were lower in the older age groups.

The difference between the youngest and oldest groups was 8.24 percentage points for males and 1.34 percentage points for females.

This exploratory comparison suggests that age-related patterns may differ by gender. It does not demonstrate how individual attitudes change with age.

### 7.5 Gender

![Gender and acceptance](05_gender_acceptance.png)

After matching 851 comparable demographic subgroup pairs across 58 countries, the following country-level averages were obtained:

| Gender | Mean acceptance |
|---|---:|
| Female | 36.83% |
| Male | 29.03% |

The average difference was 7.80 percentage points and was statistically significant.

However, differences in data availability and the broader social context should be considered when interpreting this finding.

### 7.6 Individual Survey Circumstances

![Survey circumstances](06_scenario_acceptance.png)

| Survey circumstance | Mean acceptance |
|---|---:|
| Burns the food | 9.20% |
| Refuses to have sex with him | 13.21% |
| Argues with him | 18.98% |
| Goes out without telling him | 20.05% |
| Neglects the children | 23.46% |

Neglecting the children had the highest average acceptance among the five individual circumstances, while burning the food had the lowest.

These descriptive patterns raise questions about household responsibilities, gender expectations and prevailing social norms.

### 7.7 Consistency of the Education Gap Across Countries

![Country-level education gap](07_country_education_gap.png)

Of the 66 countries included in the matched education analysis:

- 65 showed higher acceptance among subgroups with no education.
- One country showed the opposite pattern.
- The average country-level difference was 23.16 percentage points.

Timor-Leste was the only country with a reversed education gap.

The consistency of the wider pattern makes education an important area for further investigation.

### 7.8 Statistical Effect Sizes

![Friedman effect sizes](08_friedman_effect_sizes.png)

| Variable | Kendall's W |
|---|---:|
| Education | 0.7646 |
| Employment | 0.4468 |
| Age | 0.1814 |

Education showed the strongest agreement in category rankings across countries, while age showed the weakest.

Effect sizes provide additional context beyond statistical significance alone.

### 7.9 Data Coverage by Gender

![Gender data coverage](09_gender_data_coverage.png)

| Gender | Available | Missing | Data coverage |
|---|---:|---:|---:|
| Female | 1,036 | 14 | 98.67% |
| Male | 853 | 197 | 81.24% |

Missing observations were disproportionately concentrated among male subgroups.

Only 46 of the 70 countries had complete data coverage for the primary outcome.

Matched comparisons improve comparability among available observations but cannot eliminate potential bias arising from missing data.

## 8. Socioeconomic and Policy Implications

The results highlight several areas worth investigating further.

**Education and social awareness**

The consistent education gap raises questions about the relationship between educational opportunities, awareness of individual rights and attitudes towards domestic violence.

**Employment and economic security**

The differences across employment categories suggest that employment type, financial independence and economic security may be useful considerations beyond employment status alone.

**Gender and social norms**

Differences between female and male subgroup averages highlight the importance of examining how social expectations and cultural circumstances may shape reported attitudes.

**Data collection**

Unequal data coverage demonstrates the need for more complete and comparable survey data, particularly when conducting gender-based and international comparisons.

These are potential directions for further research rather than policy conclusions established by the analysis.

## 9. Limitations

- The dataset contains aggregated subgroup percentages, not individual survey responses.
- Survey weights and respondent sample sizes are unavailable.
- Reported means are unweighted summaries rather than national prevalence estimates.
- Survey years differ across countries.
- The historical data may not reflect present-day attitudes.
- Missing observations may introduce selection bias.
- Demographic dimensions may contain overlapping respondent populations.
- Potential confounding factors are not controlled for.
- The exploratory age-by-gender comparison requires further validation.
- Statistical associations do not establish causation.
- Reported acceptance of wife-beating is not a measure of actual domestic violence incidence.

## 10. Conclusion

Education showed the most consistent demographic pattern across the countries examined. Employment and gender also revealed statistically significant differences, while age-related differences were relatively small.

The findings demonstrate the importance of examining socioeconomic circumstances alongside demographic characteristics when studying attitudes towards domestic violence.

Further research using more recent, individual-level survey data would help determine whether these patterns persist after accounting for socioeconomic and cultural differences.

## 11. Technical Skills Demonstrated

- Data cleaning and validation
- Missing-data assessment
- Exploratory data analysis
- Matched statistical comparisons
- Non-parametric hypothesis testing
- Multiple-comparison correction
- Effect-size analysis
- Data visualisation
- Socioeconomic interpretation
- Reproducible analytical workflows
- Technical documentation

## 12. Tools and Libraries

| Tool | Application |
|---|---|
| Google Colab | Development and analysis |
| Microsoft Excel | Data storage and analytical outputs |
| Pandas | Data cleaning and manipulation |
| NumPy | Numerical calculations |
| SciPy | Statistical hypothesis testing |
| Statsmodels | Multiple-comparison correction |
| Matplotlib | Data visualisation |
| OpenPyXL | Excel output generation |

## 13. Reproducing the Analysis

1. Download the original dataset from Kaggle.
2. Open violence_against_women_analysis.ipynb in Google Colab.
3. Run the notebook from the beginning.
4. Upload the source dataset when prompted.
5. Run the remaining analytical sections.
6. Review the generated visualisations, statistical results and Excel outputs.

## 14. Project Files

- **violence_against_women_analysis.ipynb** — Complete analytical notebook.
- **violence_data_cleaned.xlsx** — Cleaned dataset.
- **requirements.txt** — Required Python libraries.
- **README.md** — Project documentation.
- **PNG files** — Final analytical visualisations.
- **Excel and CSV outputs** — Supporting statistical results and summary tables.

---

*Independent data analytics portfolio project.*

*Developed by Fatimah Bee.*
