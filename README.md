# Demographic and Socioeconomic Factors Associated with Acceptance of Wife-Beating

### A cross-country statistical analysis of attitudes towards domestic violence

**Python | Statistical Analysis | Socioeconomic Research | Data Visualisation**

---

## 1. Executive Summary

Violence against women is a complex social and public health issue influenced by cultural norms, socioeconomic circumstances, education and gender-related attitudes. Understanding the circumstances under which domestic violence is considered acceptable provides an important perspective on the social environment in which violence occurs.

This project examines demographic and socioeconomic differences in reported acceptance of wife-beating using 12,600 aggregated survey observations across 70 countries between 2000 and 2018.

The analysis combines exploratory data analysis, matched country-level comparisons, non-parametric statistical testing and effect size analysis to investigate whether differences across demographic groups are statistically supported and practically meaningful.

The findings indicate that:

- Education demonstrated the most consistent pattern across countries, with a difference of 23.16 percentage points between the no-education and higher-education groups.
- Acceptance was higher among subgroups receiving payment in kind than among those receiving cash payment or those who were unemployed.
- Female subgroups reported higher average acceptance than matched male subgroups.
- Age-related differences were statistically significant but comparatively small.
- The gender gap was wider among older age groups.

These findings highlight the importance of examining socioeconomic circumstances and social attitudes together rather than treating acceptance of domestic violence as an isolated demographic issue.

---

## 2. Research Background and Motivation

Domestic violence is not solely an individual or household issue. Its acceptance may also reflect broader social structures, gender expectations, educational opportunities and economic circumstances.

Education may influence access to information, awareness of individual rights and exposure to different social perspectives. Employment arrangements may reflect differences in economic security, financial independence and access to resources.

However, these relationships are complex and may vary substantially across countries and demographic groups.

This project was undertaken to investigate whether consistent patterns could be identified across countries while accounting for differences in data availability and repeated demographic observations.

The analysis focuses on reported attitudes towards wife-beating rather than the actual prevalence or incidence of domestic violence.

---

## 3. Research Questions

The project addresses the following research questions:

1. How does acceptance of wife-beating vary across education levels?
2. Are there statistically significant differences across employment categories?
3. How does acceptance differ across age groups?
4. Are there differences between matched female and male subgroups?
5. Does the gender gap vary across age groups?
6. How consistent are education-related differences across countries?
7. Which survey circumstances are associated with the highest reported acceptance?
8. Which demographic factors demonstrate the strongest consistency in subgroup rankings?
9. How might missing data and unequal survey coverage influence the interpretation of findings?

---

## 4. Dataset Description

The dataset was obtained from the publicly available Violence Against Women and Girls dataset on Kaggle.

### Dataset Overview

| Characteristic | Description |
|---|---|
| Data source | Kaggle |
| Geographical coverage | 70 countries |
| Survey period | 2000–2018 |
| Total observations | 12,600 |
| Number of variables | 8 |
| Available observations | 11,187 |
| Missing observations | 1,413 |
| Overall missing data | 11.21% |
| Primary outcome observations | 2,100 |
| Available primary outcome observations | 1,889 |
| Primary outcome coverage | 89.95% |
| Data format | Aggregated subgroup percentages |
| Dataset licence | CC0: Public Domain, as listed on Kaggle |

### Data Dictionary

| Variable | Description |
|---|---|
| RecordID | Dataset record identifier, which may repeat across observations |
| Country | Country in which the survey was conducted |
| Gender | Female or male subgroup |
| Demographics Question | Demographic classification |
| Demographics Response | Category within the demographic classification |
| Question | Survey circumstance relating to acceptance of wife-beating |
| Survey Year | Year in which the survey was conducted |
| Value | Reported percentage of the subgroup accepting wife-beating under the specified circumstance |

The observations represent aggregated survey percentages rather than individual respondents. Consequently, 12,600 observations should not be interpreted as 12,600 survey participants.

### Primary Outcome

The main statistical analysis focuses on the survey indicator:

> Wife-beating is justified for at least one specific reason.

This indicator provides a broader measure of reported acceptance across the five specific survey circumstances.

The remaining indicators are examined separately to understand how acceptance varies according to the circumstances described.

---

## 5. Data Cleaning and Quality Assessment

Before conducting statistical analysis, the dataset was inspected to identify structural inconsistencies, missing observations and potential data-quality issues.

The cleaning process involved:

- Inspecting dataset dimensions and variable types.
- Validating the presence of required columns.
- Examining missing values across demographic groups.
- Checking for exact duplicate records.
- Checking for duplicate demographic observation combinations.
- Validating percentage values.
- Reviewing repeated record identifiers.
- Exporting the cleaned dataset into Excel.

### Missing Data

Of the 12,600 observations, 1,413 contained missing acceptance percentages, representing approximately 11.21% of the dataset.

Missing values were not replaced with zero because a missing observation does not indicate that no respondents accepted wife-beating.

Missing observations were retained in the cleaned dataset for transparency. Analyses requiring complete matched observations excluded incomplete profiles.

### Gender-Based Data Availability

![Gender Data Coverage](09_gender_data_coverage.png)

For the primary outcome, data availability differed between female and male subgroups.

| Gender | Available observations | Total observations | Coverage |
|---|---:|---:|---:|
| Female | 1,036 | 1,050 | 98.67% |
| Male | 853 | 1,050 | 81.24% |

This difference is important because directly comparing all available female and male observations could introduce differences arising from unequal country and subgroup coverage.

Matched comparisons were therefore used in the main gender analysis.

---

## 6. Exploratory Data Analysis

Exploratory data analysis was conducted to understand the distribution of acceptance percentages and identify initial demographic patterns.

### Overall Distribution

| Descriptive statistic | All survey indicators |
|---|---:|
| Mean | 19.76% |
| Median | 14.90% |
| Minimum | 0.00% |
| Maximum | 86.90% |

The distribution was right-skewed, indicating that many subgroup observations reported relatively low acceptance percentages, while a smaller number reported substantially higher values.

### Primary Outcome Distribution

| Descriptive statistic | Primary outcome |
|---|---:|
| Available observations | 1,889 |
| Mean | 33.22% |
| Median | 31.00% |
| Standard deviation | 19.66 percentage points |
| Minimum | 0.00% |
| Maximum | 86.90% |

The substantial variation indicates that reported acceptance differs considerably across demographic groups and countries.

These descriptive averages are unweighted averages of available subgroup percentages. They should not be interpreted as global population prevalence estimates.

---

## 7. Statistical Methodology

### 7.1 Matched Country-Level Analysis

A methodological challenge arises because multiple demographic observations originate from the same country.

Treating every subgroup observation as statistically independent could underestimate uncertainty and overstate statistical significance.

To address this issue, observations were matched using relevant combinations of:

- Country
- Survey year
- Gender
- Demographic category

Incomplete matched profiles were excluded from the corresponding comparison.

Matched profiles were subsequently aggregated within countries so that countries, rather than individual subgroup rows, formed the units of the main statistical comparisons.

This approach reduces the influence of repeated observations and prevents countries with more available profiles from automatically receiving greater weight in the main tests.

### 7.2 Selection of Statistical Tests

| Statistical method | Purpose |
|---|---|
| Friedman test | Compare three or more matched demographic categories |
| Wilcoxon signed-rank test | Compare two matched categories |
| Kendall's W | Assess consistency in rankings across matched countries |
| Matched rank-biserial correlation | Assess the direction and magnitude of paired differences |
| Holm correction | Control the family-wise error rate across multiple statistical tests |
| Sign test | Explore the consistency of education-related differences across countries |

Non-parametric methods were selected because the analysis involved aggregated percentages, skewed distributions and matched observations.

The significance threshold was set at 0.05.

Holm correction was applied across the four main statistical tests and separately across the twelve pairwise post-hoc comparisons.

Exploratory analyses were interpreted separately from the main adjusted statistical tests.

### 7.3 Matched Sample Sizes

| Analysis | Countries included |
|---|---:|
| Education | 66 |
| Employment | 68 |
| Age | 70 |
| Gender | 58 |
| Age and gender | 58 |

Different sample sizes reflect differences in the availability of complete matched observations.

---

## 8. Education and Acceptance of Wife-Beating

![Education Analysis](01_education_acceptance.png)

Education demonstrated the most consistent pattern among the demographic factors examined using the Friedman test.

### Matched Country-Level Results

| Education level | Mean acceptance |
|---|---:|
| No education | 40.46% |
| Primary education | 38.15% |
| Secondary education | 31.09% |
| Higher education | 17.30% |

The average acceptance percentage declined progressively across education categories.

The difference between the no-education and higher-education groups was 23.16 percentage points.

### Statistical Evidence

| Measure | Result |
|---|---:|
| Countries | 66 |
| Friedman statistic | 151.39 |
| Holm-adjusted p-value | 5.28 × 10⁻³² |
| Kendall's W | 0.765 |

All six pairwise education comparisons remained statistically significant after Holm correction.

The findings indicate a highly consistent education-related pattern across the countries included in the analysis.

### Socioeconomic Interpretation

Education may be associated with access to information, awareness of legal and individual rights, exposure to alternative social perspectives and greater socioeconomic opportunities.

However, education may also be associated with household income, urbanisation, employment opportunities and other factors not independently controlled for in this analysis.

The observed differences should therefore be interpreted as associations rather than evidence that education directly causes changes in attitudes towards domestic violence.

---

## 9. Employment and Economic Circumstances

![Employment Analysis](02_employment_acceptance.png)

Employment-related differences were also observed across the matched countries.

### Matched Country-Level Results

| Employment category | Mean acceptance |
|---|---:|
| Employed for cash | 32.63% |
| Employed for kind | 40.27% |
| Unemployed | 33.72% |

Payment in kind refers to non-cash compensation, such as goods or services.

The highest average acceptance was observed among subgroups employed for kind.

### Statistical Evidence

| Measure | Result |
|---|---:|
| Countries | 68 |
| Friedman statistic | 60.76 |
| Holm-adjusted p-value | 1.92 × 10⁻¹³ |
| Kendall's W | 0.447 |

### Pairwise Comparisons

| Comparison | Mean difference | Adjusted p-value | Significant |
|---|---:|---:|---|
| Employed for kind vs cash | +7.65 pp | 2.10 × 10⁻⁹ | Yes |
| Employed for kind vs unemployed | +6.56 pp | 5.74 × 10⁻⁹ | Yes |
| Employed for cash vs unemployed | -1.09 pp | 0.096 | No |

The differences are calculated using unrounded country-level values.

### Socioeconomic Interpretation

The findings suggest that employment status alone may not adequately describe the relationship between economic circumstances and social attitudes.

The nature of employment, access to cash income, economic security and financial autonomy may be relevant dimensions for further investigation.

However, the dataset does not directly measure personal income, household wealth or control over financial resources.

It would therefore be inappropriate to conclude that payment in kind directly increases acceptance of domestic violence.

---

## 10. Age-Related Differences

![Age Analysis](03_age_acceptance.png)

### Matched Country-Level Results

| Age group | Mean acceptance |
|---|---:|
| 15–24 years | 35.68% |
| 25–34 years | 33.10% |
| 35–49 years | 32.21% |

The youngest age group reported the highest average acceptance.

The difference between the youngest and oldest age groups was approximately 3.47 percentage points.

### Statistical Evidence

| Measure | Result |
|---|---:|
| Countries | 70 |
| Friedman statistic | 25.40 |
| Holm-adjusted p-value | 6.10 × 10⁻⁶ |
| Kendall's W | 0.181 |

All three pairwise age comparisons were statistically significant after adjustment.

However, the comparatively low Kendall's W and smaller percentage-point differences indicate that age-related patterns were less pronounced than education-related patterns.

This illustrates why statistical significance should be considered alongside effect sizes and practical differences.

The data are cross-sectional and cannot establish how an individual's attitudes change as they grow older.

---

## 11. Gender Differences

![Gender Analysis](05_gender_acceptance.png)

Gender comparisons were conducted using matched demographic observations across 58 countries.

### Matched Country-Level Results

| Gender | Mean acceptance |
|---|---:|
| Female | 36.83% |
| Male | 29.03% |
| Difference | 7.80 percentage points |

### Statistical Evidence

| Measure | Result |
|---|---:|
| Countries | 58 |
| Wilcoxon statistic | 306 |
| Holm-adjusted p-value | 2.10 × 10⁻⁵ |
| Matched rank-biserial correlation | 0.642 |

The statistical analysis identified a significant difference between matched female and male subgroup percentages.

### Interpretation

Higher reported acceptance among female subgroups may reflect complex social expectations, cultural norms and circumstances in which violence has become normalised.

However, the dataset does not directly measure these mechanisms.

The findings should not be interpreted as assigning responsibility for domestic violence to women or suggesting that women are responsible for the violence they experience.

The results concern reported attitudes within the historical survey data, not responsibility for violent behaviour.

---

## 12. Age and Gender Patterns

![Age and Gender Analysis](04_age_gender_acceptance.png)

Examining age and gender together provides additional insight into patterns that may not be apparent when each demographic characteristic is examined separately.

| Age group | Female | Male | Gender gap |
|---|---:|---:|---:|
| 15–24 | 38.72% | 33.51% | 5.21 pp |
| 25–34 | 37.34% | 27.99% | 9.36 pp |
| 35–49 | 37.38% | 25.27% | 12.10 pp |

Female subgroup averages remained relatively stable across age categories, while male subgroup averages were lower in the older age categories.

Consequently, the gender gap was wider among the older age groups.

The difference between the youngest and oldest age groups was approximately 1.34 percentage points among female subgroups and 8.24 percentage points among male subgroups.

An exploratory paired comparison provided statistical evidence that these age-related differences varied by gender.

Nevertheless, these findings represent comparisons between different age groups rather than changes in the attitudes of the same individuals over time.

---

## 13. Cross-Country Differences

### Country-Level Data Coverage

Although the dataset covers 70 countries, only 46 countries had complete primary outcome coverage.

Country-level comparisons therefore require consideration of both acceptance percentages and data availability.

### Selected Countries with Complete Coverage

| Country | Mean acceptance |
|---|---:|
| Democratic Republic of the Congo | 66.40% |
| Timor-Leste | 64.24% |
| Colombia | 4.65% |

Substantial variation was observed across countries.

However, these figures represent unweighted averages of demographic subgroup percentages and should not be interpreted as nationally representative prevalence estimates.

Differences in survey years, demographic composition, social circumstances and survey implementation may contribute to the observed variation.

### Consistency of Education-Related Differences

![Country Education Gap](07_country_education_gap.png)

Among the 66 countries included in the matched education analysis:

- 65 countries demonstrated higher average acceptance among subgroups with no education than among those with higher education.
- Timor-Leste was the only country with a reversed average education gap.

This consistency strengthens the descriptive evidence that education is an important dimension associated with acceptance of wife-beating.

The exception also demonstrates that demographic relationships should not be assumed to operate identically across every country.

---

## 14. Acceptance Across Survey Circumstances

![Scenario Analysis](06_scenario_acceptance.png)

The dataset includes five specific circumstances under which respondents were asked whether wife-beating was justified.

| Survey circumstance | Mean acceptance |
|---|---:|
| Neglects the children | 23.46% |
| Goes out without telling her husband | 20.05% |
| Argues with her husband | 18.98% |
| Refuses to have sex with her husband | 13.21% |
| Burns the food | 9.20% |

Neglecting children was associated with the highest average reported acceptance among the five specific circumstances, while burning food was associated with the lowest.

These differences may reflect social expectations surrounding motherhood, household responsibilities, marital relationships and gender roles.

The scenario averages are descriptive and are based on available subgroup observations with differing levels of coverage.

They should not be interpreted as evidence that any circumstance justifies domestic violence.

---

## 15. Statistical Significance and Effect Sizes

![Statistical Effect Sizes](08_friedman_effect_sizes.png)

### Summary of Main Statistical Tests

| Factor | Statistical test | Adjusted p-value | Effect size |
|---|---|---:|---:|
| Education | Friedman | 5.28 × 10⁻³² | W = 0.765 |
| Employment | Friedman | 1.92 × 10⁻¹³ | W = 0.447 |
| Age | Friedman | 6.10 × 10⁻⁶ | W = 0.181 |
| Gender | Wilcoxon | 2.10 × 10⁻⁵ | r = 0.642 |

All four main comparisons remained statistically significant after Holm correction.

Education demonstrated the highest Kendall's W among the three factors assessed using the Friedman test, followed by employment and age.

Kendall's W measures consistency in rankings across matched countries, while the matched rank-biserial correlation measures paired differences.

These effect sizes describe different statistical properties and should not be directly ranked against one another.

### Why Effect Sizes Matter

A statistically significant result does not necessarily indicate a substantial practical difference.

For example, age-related differences were statistically significant, but the average difference between the youngest and oldest groups was relatively small.

Education-related differences demonstrated both statistical significance and substantially larger percentage-point differences.

Considering both statistical evidence and practical magnitude provides a more informative interpretation of the findings.

---

## 16. Socioeconomic and Public Policy Implications

### Education and Access to Information

The consistent education-related differences suggest that access to education may be an important dimension to consider in research on attitudes towards domestic violence.

Educational initiatives addressing gender equality, individual rights and healthy relationships may be relevant areas for further investigation.

However, the effectiveness of such initiatives cannot be established from this dataset alone.

### Economic Security and Financial Independence

The employment findings highlight the importance of distinguishing employment status from the quality and nature of employment.

Future socioeconomic research could investigate whether income stability, financial autonomy, household wealth and access to financial services are associated with attitudes towards domestic violence.

### Gender Norms and Community Engagement

The gender-related findings suggest that research and community engagement should consider attitudes across both female and male populations.

Understanding the social circumstances in which harmful attitudes become normalised may support the development of more context-sensitive interventions.

### Context-Specific Policy Development

Substantial cross-country differences indicate that demographic patterns should be interpreted within their social, historical and institutional contexts.

Interventions developed for one population may not necessarily produce equivalent outcomes elsewhere.

The findings provide exploratory evidence that may help identify areas for further research rather than direct evidence of policy effectiveness.

---

## 17. Research Limitations

### Aggregated Survey Data

The dataset contains subgroup-level percentages rather than individual survey responses.

Individual-level relationships cannot be established, and subgroup-level patterns should not automatically be applied to individual respondents.

### Absence of Survey Weights

Respondent sample sizes and survey weights are unavailable.

Consequently, the calculated averages cannot be interpreted as population-weighted national or global estimates.

### Overlapping Demographic Categories

The same underlying respondents may contribute to multiple demographic classifications.

Matching and country-level aggregation reduce the influence of repeated subgroup observations but do not eliminate all underlying dependencies.

### Missing Data

Data availability differs across countries, genders and demographic categories.

Complete-profile analysis may introduce selection bias if excluded observations differ systematically from included observations.

### Historical Survey Period

The surveys were conducted between 2000 and 2018.

The results may not reflect contemporary attitudes, particularly in countries that have experienced substantial social, economic or policy changes.

### Cross-Sectional Design

The analysis compares demographic groups rather than following individuals over time.

Causal relationships and changes in individual attitudes cannot be established.

### Unmeasured Confounding Factors

The dataset does not independently account for factors such as:

- Household income and wealth
- Urban or rural residence
- Access to healthcare and social services
- Legal protections
- Exposure to domestic violence
- Household financial autonomy

These factors may influence the observed relationships.

### Attitudes Versus Actual Violence

Reported acceptance of wife-beating is not equivalent to the actual occurrence, prevalence or severity of domestic violence.

The findings must therefore be interpreted within the scope of the survey questions.

---

## 18. Recommendations for Future Research

Future research could extend this analysis through:

1. Accessing more recent individual-level survey datasets.
2. Incorporating survey weights and respondent sample sizes.
3. Examining household income, wealth and financial autonomy.
4. Investigating urban and rural differences.
5. Applying multivariable statistical models to account for potential confounding factors.
6. Exploring multilevel models that account for individual and country-level characteristics.
7. Examining changes in attitudes across multiple survey periods.
8. Investigating relationships between reported attitudes and actual experiences of domestic violence.
9. Evaluating the effectiveness of education and community-based interventions.

These extensions would support a more comprehensive understanding of the relationship between socioeconomic circumstances and attitudes towards domestic violence.

---

## 19. Conclusion

This project investigated demographic and socioeconomic patterns in reported acceptance of wife-beating across 70 countries using historical aggregated survey data.

Education demonstrated the most consistent pattern across the matched countries, with substantially lower average acceptance among subgroups with higher education.

Employment-related findings suggest that the nature of economic participation may be relevant beyond employment status alone. Gender differences were also statistically supported, while age-related differences were comparatively small.

The analysis demonstrates the importance of considering statistical significance, effect sizes, data coverage and practical interpretation together.

More broadly, the findings highlight the need to understand attitudes towards domestic violence within their socioeconomic and social contexts.

Although the available data cannot establish causal relationships or nationally representative prevalence estimates, the observed patterns provide a foundation for further research into education, economic circumstances, gender norms and social attitudes.

---

## 20. Analytical Workflow

The project was completed through five analytical stages.

| Stage | Description |
|---|---|
| Part 1 | Data cleaning and validation |
| Part 2 | Exploratory data analysis |
| Part 3 | Focused analysis of the primary outcome |
| Part 4 | Matched statistical analysis and effect sizes |
| Part 5 | Final visualisations and analytical findings |

The complete workflow is documented in the Python notebook, including code, statistical outputs, visualisations and interpretations.

---

## 21. Repository Guide

### Main Project Files

| File | Description |
|---|---|
| [violence_against_women_analysis.ipynb](violence_against_women_analysis.ipynb) | Complete Python analysis |
| [violence_data.csv](violence_data.csv) | Original dataset |
| [violence_data_cleaned.xlsx](violence_data_cleaned.xlsx) | Cleaned dataset |
| [portfolio_summary_tables.xlsx](portfolio_summary_tables.xlsx) | Consolidated analytical results |
| [requirements.txt](requirements.txt) | Required Python libraries |

### Analytical Outputs

| File | Description |
|---|---|
| country_education_gap.csv | Country-level education differences |
| country_summary.csv | Country averages and data coverage |
| employment_posthoc.csv | Employment pairwise comparisons |
| gender_coverage.csv | Gender-based data availability |
| key_findings.csv | Summary of analytical findings |
| limitations.csv | Research and methodological limitations |
| posthoc_comparisons.csv | Pairwise statistical comparisons |
| statistical_results.csv | Statistical test results and effect sizes |

The repository also contains nine visualisations generated during the final analytical stage.

---

## 22. Reproducing the Analysis

The notebook was developed using Google Colab.

To reproduce the analysis:

1. Download the Python notebook and original CSV dataset.
2. Open the notebook in Google Colab.
3. Install the required libraries if necessary.
4. Run the notebook sequentially.
5. Upload violence_data.csv when prompted.
6. Review the generated statistical results, visualisations and Excel outputs.

The Python dependencies are documented in requirements.txt.

---

## 23. Tools and Technical Skills

| Tool | Application |
|---|---|
| Python | Data processing and statistical analysis |
| Pandas | Data cleaning, transformation and aggregation |
| NumPy | Numerical operations |
| SciPy | Non-parametric statistical testing |
| Statsmodels | Multiple comparison correction |
| Matplotlib | Data visualisation |
| OpenPyXL | Excel data processing and export |
| Google Colab | Notebook development and execution |
| GitHub | Project documentation and version control |

### Technical Competencies Demonstrated

- Data cleaning and validation
- Exploratory data analysis
- Missing data assessment
- Matched statistical comparisons
- Non-parametric hypothesis testing
- Multiple comparison correction
- Effect size interpretation
- Data visualisation
- Socioeconomic research interpretation
- Reproducible analytical workflows

---

## 24. Data Source and Licence

**Dataset:** Violence Against Women and Girls

**Source:** [Kaggle — Violence Against Women and Girls](https://www.kaggle.com/datasets/andrewmvd/violence-against-women-and-girls/data)

**Dataset licence:** CC0: Public Domain, as listed on Kaggle.

The original dataset is acknowledged to maintain research transparency and support reproducibility.

This project uses publicly available aggregated survey data for educational and analytical purposes.

---

## 25. Author

**Fatimah Bee**

Master's in Data Analytics

Singapore University of Social Sciences (SUSS)

Areas of interest: Data Analytics, Socioeconomic Research, Public Policy, Healthcare Analytics and Artificial Intelligence.
