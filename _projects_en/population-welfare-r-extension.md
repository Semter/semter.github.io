---
layout: single
title: "Population Structure and Social Welfare Expenditure: Reproducible R Extension"
heading: "Population Structure and Social Welfare Expenditure: Reproducible R Extension"
subtitle: Independent R analysis rebuilt from official DGBAS data, 2011–2021
description: "Using public DGBAS data for Taiwan's 22 counties and cities from 2011 to 2021, this project independently reconstructs and extends an undergraduate class study in R, with emphasis on measurement, model diagnostics, and limits of inference."
category: Independent reproducible R extension
status: Completed
tools:
- R
summary: Using public DGBAS data for 22 counties and cities, 2011–2021, this independent R extension of a class study checks measurement, high-leverage counties, and shared time trends in the national series.
badges:
- R
- Reproducible Analysis
- Completed
repo_url: https://github.com/Semter/taiwan-welfare-r-analysis
featured: true
order: 0
lang: en
translation_url: /projects/population-welfare-r-extension/
published: true
permalink: /en/projects/population-welfare-r-extension/
author_profile: true
excerpt: "Using public DGBAS data for 22 counties and cities, 2011–2021, this independent R extension of a class study checks measurement, high-leverage counties, and shared time trends in the national series."
---

## Motivation and Data Scope

The original course report did not define its "welfare expenditure share." This project returns to public data from the DGBAS county and city indicator query system for 2011–2021 and independently reconstructs and extends that study in R. The emphasis is on stating the measurement clearly, then checking model diagnostics and the limits of inference. The data cover 10 indicators × 11 years × 23 areas (the national total + 22 counties and cities), or 2,530 observations, with 0 missing values and 0 duplicate keys. The two outcomes are:

- **Y1289**: social-welfare expenditure as a share of total expenditure (%), the budget share devoted to social welfare.
- **Y843**: net social-welfare expenditure per capita (NTD per person), **nominal, not CPI-deflated**.

This is an **independent, reproducible R extension** built from official DGBAS public data. It is **not** a reproduction of the original three-person JASP course report, and it does not claim that its values match the course results. See the original course study, [Population Structure and Social Welfare Expenditure]({{ '/en/projects/population-welfare-expenditure/' | relative_url }}), and the full code and report on [GitHub](https://github.com/Semter/taiwan-welfare-r-analysis).

## Four Core Analyses and Diagnostic Findings

### 1. Municipalities vs. Non-Municipalities (2011, 2016, 2021)

**Question:** Do municipalities and non-municipalities differ on the social-welfare expenditure indicators, and does any gap persist over the 11 years?

**Method and diagnostics:** Welch t-tests for 2011, 2016, and 2021, with 95% confidence intervals and Holm adjustment across years. Municipality status follows the historical definition: 5 municipalities in 2011–2014, and 6 after Taoyuan's upgrade in 2015. A sensitivity check treats Taoyuan as a municipality in 2011.

**Finding:** In 2011, municipalities' Y1289 averaged **9.43 percentage points** above non-municipalities (95% CI [6.13, 12.72], Holm p < .001). By 2016 and 2021 the gap had narrowed to +2.01 and +2.49 percentage points, and the Holm-adjusted p-value was .107 in both years, not below .05. For Y843, the 95% confidence intervals for the group difference included 0 in all three years (p = .185, .778, .418).

<figure>
  <img src="{{ '/images/projects/population-welfare-r-extension/fig01_county_distribution_outliers.png' | relative_url }}" alt="Box plots: distributions of Y1289, social-welfare expenditure as a share of total expenditure, and Y843, net social-welfare expenditure per capita, for municipalities and non-municipalities in 2011, 2016, and 2021. Municipalities' Y1289 is clearly higher in 2011; Lienchiang County is a high outlier on Y843; Taoyuan City is labeled in the non-municipality group in 2011." width="3300" height="2160" loading="lazy">
  <figcaption class="meta">Figure 1 | Distribution of county social-welfare expenditure indicators: municipalities and non-municipalities (2011, 2016, 2021). Y843 is in nominal NTD, not CPI-deflated. Figure labels are in Chinese.</figcaption>
</figure>

### 2. Cross-Sectional Regression and High-Leverage Diagnosis (n = 22)

**Question:** Can county population structure explain differences in social-welfare expenditure across counties?

**Method and diagnostics:** Cross-sectional multiple regression on the 22 counties and cities, using the age share 15–64 as the compositional reference and checking VIF, with HC3 robust standard errors. Leverage and Cook's distance were then examined, with sensitivity checks excluding influential points and excluding offshore counties.

**Finding:** The 2021 Y843 main model looks reasonably strong at first glance, with an adjusted R² of 0.623. Diagnostics show that Lienchiang County has extreme leverage: hᵢᵢ = 0.870 (2011), 0.827 (2016), and 0.855 (2021), that is, 0.83–0.87. Excluding Taipei City and Lienchiang County reduces the adjusted R² of the 2021 Y843 model from **0.623 to 0.085**. With only 22 counties, a cross-sectional regression can be driven by a few extreme jurisdictions.

<figure>
  <img src="{{ '/images/projects/population-welfare-r-extension/fig02_eleven_year_trends.png' | relative_url }}" alt="Line charts: 2011–2021 trajectories of Y1289, Y843, and the population share aged 65 and over for the 22 counties and cities and the national total, with municipality, non-municipality, and county means. The share aged 65 and over rises in every county and city." width="3600" height="1680" loading="lazy">
  <figcaption class="meta">Figure 2 | Eleven-year trajectories for the 22 counties and cities and the national total (2011–2021). The national total is an official aggregate, not the county mean. Figure labels are in Chinese.</figcaption>
</figure>

### 3. Panel Data: Two-Way Fixed Effects (22 Counties × 11 Years)

**Question:** After controlling both for differences between counties that do not change over time and for shocks common to all counties in a given year, is population structure still associated with social-welfare expenditure?

**Method and diagnostics:** Two-way fixed-effects models on the panel of 22 counties × 11 years, with county-clustered robust standard errors (Arellano HC1). Because there are only 22 clusters, p-values and 95% confidence intervals use t(G − 1), that is, t(21). Municipality status changed during the study period only through Taoyuan's upgrade in 2015, so it is not included in this model.

```r
vc_cl <- plm::vcovHC(fe, type = "HC1", cluster = "group")
G <- length(unique(panel$place)); dfree <- G - 1   # few clusters: p-values and 95% CIs use t(G - 1)
```

**Finding:** Only Y1289 shows a significant negative association with the share aged 65 and over: coefficient −1.57 (−1.566), county-clustered SE 0.544, t(21), p = .009, 95% CI [−2.70, −0.43]. No coefficient in the Y843 main model reached .05 with county-clustered standard errors.

<figure>
  <img src="{{ '/images/projects/population-welfare-r-extension/fig05_model_sensitivity_forest.png' | relative_url }}" alt="Forest plot: coefficients and 95% confidence intervals for population-structure variables on Y1289 and Y843, comparing 2021 cross-sectional OLS (HC3), exclusion of influential points, exclusion of three offshore counties, and 2011–2021 two-way fixed effects (county-clustered SE, t(21)). Only the two-way fixed-effects coefficient on the share aged 65 and over for Y1289 is a filled point (p &lt; .05)." width="3600" height="2100" loading="lazy">
  <figcaption class="meta">Figure 5 | Model and sensitivity comparison of population-structure coefficients (95% confidence intervals). Only the two-way fixed-effects coefficient on the share aged 65 and over for Y1289 reaches p &lt; .05. Figure labels are in Chinese.</figcaption>
</figure>

### 4. Spurious-Regression Check on the 11-Year National Series

**Question:** If the 11-year national series is regressed directly, is an apparently significant association real, or is it produced by a shared time pattern?

**Method and diagnostics:** Residuals from the level OLS were checked with the Durbin–Watson statistic, the Breusch–Godfrey test, and the ACF. Specifications adding a linear trend, using first differences, and using first differences plus a linear time trend were then compared.

```r
m_d <- lm(dy ~ dx, data = dfd)
## (e) first differences + linear time trend: if a shared linear trend remains after differencing
##     (quadratic curvature in levels), adding t should change the slope noticeably
m_e <- lm(dy ~ dx + t, data = dfd)
```

**Finding:** Level-regression residuals show strong positive autocorrelation: DW = 0.41–0.50, and residual ACF(1) ≈ 0.58–0.60. Results that appeared significant after adding a linear trend or first-differencing all disappeared once a linear time trend was added to the differenced model: across 6 specifications, p = .585–.963, and none was below .05. The apparent association reflects shared nonlinear time patterns.

<figure>
  <img src="{{ '/images/projects/population-welfare-r-extension/fig04_national_ts_spurious_check.png' | relative_url }}" alt="National 11-year series check: in levels, the share aged 65 and over rises steadily while both welfare indicators fall and then rise in a U shape; after first differencing, the series still rise over time; lag-1 residual autocorrelation from simple OLS on the share aged 65 and over is near 0.6, with DW = 0.48 (p &lt; .001) for Y1289 and DW = 0.43 (p &lt; .001) for Y843." width="3300" height="2460" loading="lazy">
  <figcaption class="meta">Figure 4 | National 11-year series: shared trends and residual autocorrelation (n = 11). Figure labels are in Chinese.</figcaption>
</figure>

## Scope and Limitations

All findings are exploratory ecological (county-level) associations. They cannot be generalized to individuals or interpreted as causal or policy effects, and this project does not reproduce the original JASP course report. Y843 is in nominal NTD and is not CPI-deflated. The cross-sectional sample has only 22 counties and is sensitive to a few high-leverage counties. The panel has only 22 clusters, and cross-sectional dependence cannot be ruled out. The national series covers only 11 years, leaving 10 observations after first-differencing.

<p><a href="https://github.com/Semter/taiwan-welfare-r-analysis">Full reproducible code and report on GitHub</a> · <a href="{{ '/en/projects/population-welfare-expenditure/' | relative_url }}">Original course study: Population Structure and Social Welfare Expenditure</a></p>
