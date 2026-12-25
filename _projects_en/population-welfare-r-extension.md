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

## Key Conclusions

- **Special and non-special municipalities did not differ consistently**: The data do not support the idea that special municipalities consistently spent more on social welfare than non-special municipalities. The earlier gap in the share of spending devoted to social welfare had clearly narrowed in later years, and per-person social-welfare spending showed no clear difference in any year.
- **A single-year comparison across counties is easily pulled by extreme counties**: A single-year result that looks strongly related actually depends heavily on a few extreme counties, such as Lienchiang County and Taipei City. Once they are removed, the explanatory power drops sharply.
- **After accounting for county and year differences, most associations no longer hold**: Once each county's own lasting differences and the year-to-year shifts shared nationwide are set aside, the only remaining link is a negative association between the social-welfare share of spending and the share of older residents. Per-person social-welfare spending shows no clear association.
- **The apparent link in the national long-term data comes from a shared movement over time**: The 11-year national data look related mainly because population aging and social-welfare spending both changed as time passed. After accounting for that shared time trend, there is no evidence that the two are genuinely linked.

## Motivation & Data Scope

The original course report did not define its "welfare expenditure share." This project returns to public DGBAS county and city indicator data for 2011–2021 (Taiwan's 22 counties and cities plus the national total) and independently reconstructs and extends that study in R, stating the measurement first and then checking diagnostics and the limits of inference. The two outcomes are:

- **Y1289**: social-welfare expenditure as a share of total expenditure (%).
- **Y843**: net social-welfare expenditure per capita (NTD per person), **nominal, not CPI-deflated**.

This is an **independent, reproducible R extension**, **not** a reproduction of the original three-person JASP course report. See the original course study, [Population Structure and Social Welfare Expenditure]({{ '/en/projects/population-welfare-expenditure/' | relative_url }}), and the full code and report on [GitHub](https://github.com/Semter/taiwan-welfare-r-analysis).

## Core Analyses & Figures

### 1. Municipalities vs. Non-Municipalities (2011, 2016, 2021)

**Question:** Do the two groups differ on the social-welfare indicators, and does any gap persist?

**Method:** Welch t-tests with 95% confidence intervals for each year, with Holm adjustment across years; municipality status follows the historical definition, so Taoyuan counts only after its 2015 upgrade.

**Finding:** The 2011 Y1289 group difference has a 95% CI of [6.13, 12.72]; by 2016 and 2021 the gap had shrunk to +2.01 and +2.49 percentage points (Holm p = .107 in both years). For Y843, the difference's confidence interval included 0 in all three years (p = .185, .778, .418).

<figure>
  <img src="{{ '/images/projects/population-welfare-r-extension/fig01_county_distribution_outliers.png' | relative_url }}" alt="Box plots: distributions of Y1289, social-welfare expenditure as a share of total expenditure, and Y843, net social-welfare expenditure per capita, for municipalities and non-municipalities in 2011, 2016, and 2021. Municipalities' Y1289 is clearly higher in 2011; Lienchiang County is a high outlier on Y843; Taoyuan City is labeled in the non-municipality group in 2011." width="3300" height="2160" loading="lazy">
  <figcaption class="meta">Figure 1 | Distribution of county social-welfare expenditure indicators: municipalities and non-municipalities (2011, 2016, 2021). Y843 is in nominal NTD, not CPI-deflated. Figure labels are in Chinese.</figcaption>
</figure>

### 2. Cross-Sectional Regression and High-Leverage Diagnosis

**Question:** Can county population structure explain differences in social-welfare expenditure across counties?

**Method:** Cross-sectional multiple regression (HC3 robust standard errors), checking VIF, leverage, and Cook's distance, with sensitivity checks excluding influential points and offshore counties.

**Finding:** Lienchiang County's leverage is hᵢᵢ = 0.870 (2011), 0.827 (2016), and 0.855 (2021). The apparently solid fit nearly disappears once Taipei City and Lienchiang County are removed, showing that a few extreme jurisdictions can drive the cross-sectional result.

<figure>
  <img src="{{ '/images/projects/population-welfare-r-extension/fig02_eleven_year_trends.png' | relative_url }}" alt="Line charts: 2011–2021 trajectories of Y1289, Y843, and the population share aged 65 and over for the 22 counties and cities and the national total, with municipality, non-municipality, and county means. The share aged 65 and over rises in every county and city." width="3600" height="1680" loading="lazy">
  <figcaption class="meta">Figure 2 | Eleven-year trajectories for the 22 counties and cities and the national total (2011–2021). The national total is an official aggregate, not the county mean. Figure labels are in Chinese.</figcaption>
</figure>

### 3. Panel Data: Two-Way Fixed Effects (22 Counties × 11 Years)

**Question:** After removing county differences that do not change over time and shocks common to all counties in a given year, is population structure still associated with social-welfare expenditure?

**Method:** Two-way fixed-effects models with county-clustered robust standard errors (Arellano HC1), with inference based on t(G − 1).

```r
vc_cl <- plm::vcovHC(fe, type = "HC1", cluster = "group")
G <- length(unique(panel$place)); dfree <- G - 1   # p-values and 95% CIs use t(G - 1)
```

**Finding:** The only significant association has a county-clustered SE of 0.544 and a 95% CI of [−2.70, −0.43]; no other coefficient reached .05 with clustered standard errors.

<figure>
  <img src="{{ '/images/projects/population-welfare-r-extension/fig05_model_sensitivity_forest.png' | relative_url }}" alt="Forest plot: coefficients and 95% confidence intervals for population-structure variables on Y1289 and Y843, comparing 2021 cross-sectional OLS (HC3), exclusion of influential points, exclusion of three offshore counties, and 2011–2021 two-way fixed effects (county-clustered SE, t(21)). Only the two-way fixed-effects coefficient on the share aged 65 and over for Y1289 is a filled point (p &lt; .05)." width="3600" height="2100" loading="lazy">
  <figcaption class="meta">Figure 5 | Model and sensitivity comparison of population-structure coefficients (95% confidence intervals). Only the two-way fixed-effects coefficient on the share aged 65 and over for Y1289 reaches p &lt; .05. Figure labels are in Chinese.</figcaption>
</figure>

### 4. Spurious-Regression Check on the 11-Year National Series

**Question:** When the national series is regressed directly, is an apparently significant association real, or produced by a shared time pattern?

**Method:** Level-regression residuals were checked with the Durbin–Watson statistic, the Breusch–Godfrey test, and the ACF, then compared with specifications adding a linear trend, using first differences, and using first differences plus a linear time trend.

```r
m_d <- lm(dy ~ dx, data = dfd)
## (e) first differences + linear time trend: if a shared linear trend remains after differencing
##     (quadratic curvature in levels), adding t should change the slope noticeably
m_e <- lm(dy ~ dx + t, data = dfd)
```

**Finding:** Level residuals have ACF(1) ≈ 0.58–0.60. Results that still looked significant after adding a linear trend or first-differencing alone all disappeared once the differenced model also controlled for a linear time trend, indicating that the apparent association reflects shared nonlinear time patterns.

<figure>
  <img src="{{ '/images/projects/population-welfare-r-extension/fig04_national_ts_spurious_check.png' | relative_url }}" alt="National 11-year series check: in levels, the share aged 65 and over rises steadily while both welfare indicators fall and then rise in a U shape; after first differencing, the series still rise over time; lag-1 residual autocorrelation from simple OLS on the share aged 65 and over is near 0.6, with DW = 0.48 (p &lt; .001) for Y1289 and DW = 0.43 (p &lt; .001) for Y843." width="3300" height="2460" loading="lazy">
  <figcaption class="meta">Figure 4 | National 11-year series: shared trends and residual autocorrelation. Figure labels are in Chinese.</figcaption>
</figure>

## Scope & Limitations

- All findings are exploratory ecological (county-level) associations; they cannot be generalized to individuals or read as causal or policy effects.
- Y843 is in nominal NTD and is not CPI-deflated.
- Cross-sectional results are sensitive to a few high-leverage counties, and county-clustered inference cannot rule out cross-sectional dependence.

<p><a href="https://github.com/Semter/taiwan-welfare-r-analysis">Full reproducible code and report on GitHub</a> · <a href="{{ '/en/projects/population-welfare-expenditure/' | relative_url }}">Original course study: Population Structure and Social Welfare Expenditure</a></p>
