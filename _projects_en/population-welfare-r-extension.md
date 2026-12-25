---
layout: single
title: "Population Structure and Social Welfare Expenditure: R Extension"
heading: "Population Structure and Social Welfare Expenditure: R Extension"
subtitle: An R extension rebuilt from 2011–2021 DGBAS public data
description: "Using public DGBAS data for Taiwan's 22 counties and cities from 2011 to 2021, this project independently reconstructs and extends an undergraduate class study in R, and adds several checks the original did not include."
category: R extension
status: Completed
tools:
- R
summary: Using public DGBAS data for 22 counties and cities, 2011–2021, this independent R extension of a class study compares two ways of measuring spending and checks extreme counties and time trends.
badges:
- R
- R Extension
- Completed
repo_url: https://github.com/Semter/taiwan-welfare-r-analysis
featured: true
order: 0
lang: en
translation_url: /projects/population-welfare-r-extension/
published: true
permalink: /en/projects/population-welfare-r-extension/
author_profile: true
excerpt: "Using public DGBAS data for 22 counties and cities, 2011–2021, this independent R extension of a class study compares two ways of measuring spending and checks extreme counties and time trends."
---

## Why I Did This Extension

In my sophomore Communication Statistics course, my group used JASP for a project on population structure and social welfare expenditure. After taking a few more statistics courses, I started to wonder: would the conclusions we reached back then still hold up with more years of data and more careful checks? I also wanted to use the chance to go through the whole workflow myself in R, from cleaning the data to running the analysis, making the charts, and writing up the results.

## How It Differs from the Original Course Project

| | Original course project | This R extension |
|---|---|---|
| Tool | JASP | R |
| Data | County data for three years (ROC 100, 105, and 110), plus national data for ROC 100–110 | DGBAS data for 2011–2021, every year for all 22 counties and cities |
| Methods | t-tests, one-way ANOVA, and simple linear regression | Builds on the t-tests and regression, and adds a comparison of two ways of measuring spending, checks for extreme counties, controls for county and year differences, and checks time trends |
| Checks not done | Did not check whether a few extreme counties were driving the results, and did not deal with time trends | Adds all of these checks |

This extension is **not** a redo of the original three-person JASP report. It picks up where that project left off and asks a few more questions. See the original course project, [Population Structure and Social Welfare Expenditure]({{ '/en/projects/population-welfare-expenditure/' | relative_url }}).

## Why I Added Each Check

- **Comparing two ways of measuring spending**: one is social-welfare spending as a share of the budget, the other is spending per person. I wanted to see whether the conclusion changes just because spending is measured differently.
- **Removing extreme counties (such as Lienchiang and Taipei)**: I wanted to check whether the whole pattern was being driven by one or two unusual counties.
- **Controlling for county and year differences (fixed effects)**: each county starts from a different baseline, and some changes happen to every county in the same year. I wanted to set those two things aside and see whether population structure and social-welfare spending are still related.
- **Removing the trend from the national time series**: I wanted to check whether the two numbers only look related because both happen to change over time.

## Key Findings

- **Special and non-special municipalities did not keep differing**: the data do not support the idea that special municipalities always spent more on social welfare than non-special municipalities. Early on there was a gap in the share of the budget spent on social welfare, but it clearly narrowed later. Per-person social-welfare spending showed no clear gap in any year.
- **A single-year regression across counties is easily pulled up by one or two extreme counties**: looking at one year at a time, population structure and social-welfare spending seemed fairly related, but that result leaned heavily on a few unusual counties such as Lienchiang County and Taipei City. Once they were removed, the relationship mostly disappeared.
- **After setting aside county and year differences, most relationships go away**: the only one left is a negative relationship between the share of the budget spent on social welfare and the share of older residents. Per-person spending shows no clear relationship.
- **The national 11-year data look related, but mostly because both changed over time**: population aging and social-welfare spending both changed as the years went by. Once that shared movement over time is removed, there is no evidence that the two are really related.

## Data Used

The original course report did not explain how its "welfare expenditure share" was calculated, so I went back to the DGBAS county and city indicator database and rebuilt the data from the public figures for 2011–2021 (Taiwan's 22 counties and cities plus the national total). I looked at two measures of social-welfare spending:

- **Y1289**: social-welfare expenditure as a share of total expenditure (%).
- **Y843**: net government social-welfare expenditure per capita (NTD per person), in **nominal amounts, not adjusted for inflation with the CPI**.

The full code and report are on [GitHub](https://github.com/Semter/taiwan-welfare-r-analysis).

## Analyses & Figures

### 1. Municipalities vs. Non-Municipalities (2011, 2016, 2021)

**Question:** Do the two groups differ in social-welfare spending, and if there is a gap, does it last?

**What I did:** I compared the two groups each year with Welch t-tests and looked at the 95% confidence intervals, using the Holm adjustment when comparing several years. Municipality status follows the definition at the time, so Taoyuan only counts as a municipality after it was upgraded in 2015.

**What I found:** In 2011, the 95% CI for the Y1289 gap between the groups was [6.13, 12.72], a clear gap. By 2016 and 2021, the gap had shrunk to +2.01 and +2.49 percentage points (Holm p = .107 in both years). For Y843, the confidence interval for the gap included 0 in all three years (p = .185, .778, .418), so there was no clear difference.

<figure>
  <img src="{{ '/images/projects/population-welfare-r-extension/fig01_county_distribution_outliers-en.png' | relative_url }}" alt="Box plots: distributions of Y1289, social-welfare expenditure as a share of total expenditure, and Y843, net social-welfare expenditure per capita, for municipalities and non-municipalities in 2011, 2016, and 2021. Municipalities' Y1289 is clearly higher in 2011; Lienchiang County is a high outlier on Y843; Taoyuan City is labeled in the non-municipality group in 2011." width="3300" height="2160" loading="lazy">
  <figcaption class="meta">Figure 1 | Distribution of county social-welfare expenditure indicators: municipalities and non-municipalities (2011, 2016, 2021). Y843 is in nominal NTD, not CPI-deflated.</figcaption>
</figure>

### 2. With Only One Year of Data, Do Extreme Counties Pull the Result?

**Question:** Can a county's population structure explain why social-welfare spending differs across counties?

**What I did:** I ran a multiple regression on the 22 counties and cities for a single year (with HC3 robust standard errors), checked whether any county had an unusually large influence on the result (VIF, leverage, and Cook's distance), and then tried removing the influential counties and the offshore counties to see whether the result changed.

**What I found:** Lienchiang County's leverage was hᵢᵢ = 0.870 (2011), 0.827 (2016), and 0.855 (2021), which means it had an unusually strong pull on the regression line. The fit, which did not look low at first, almost disappeared once Taipei City and Lienchiang County were removed. So a single-year result was very likely pulled up by one or two extreme counties.

<figure>
  <img src="{{ '/images/projects/population-welfare-r-extension/fig02_eleven_year_trends-en.png' | relative_url }}" alt="Line charts: 2011–2021 trajectories of Y1289, Y843, and the population share aged 65 and over for the 22 counties and cities and the national total, with municipality, non-municipality, and county means. The share aged 65 and over rises in every county and city." width="3600" height="1680" loading="lazy">
  <figcaption class="meta">Figure 2 | Eleven-year trajectories for the 22 counties and cities and the national total (2011–2021). The national total is an official aggregate, not the county mean.</figcaption>
</figure>

### 3. Pooling 11 Years and Setting Aside County and Year Differences (Two-Way Fixed Effects)

**Question:** After setting aside the ways counties differ from each other to begin with, and the changes that hit every county in the same year, is population structure still related to social-welfare spending?

**What I did:** I fitted two-way fixed-effects models on data for 22 counties and cities over 11 years, with county-clustered robust standard errors (Arellano HC1). p-values and confidence intervals use t(G − 1).

```r
vc_cl <- plm::vcovHC(fe, type = "HC1", cluster = "group")
G <- length(unique(panel$place)); dfree <- G - 1   # p-values and 95% CIs use t(G - 1)
```

**What I found:** Only one relationship was significant, with a county-clustered SE of 0.544 and a 95% CI of [−2.70, −0.43]. None of the other coefficients reached .05 with clustered standard errors.

<figure>
  <img src="{{ '/images/projects/population-welfare-r-extension/fig05_model_sensitivity_forest-en.png' | relative_url }}" alt="Forest plot: coefficients and 95% confidence intervals for population-structure variables on Y1289 and Y843, comparing 2021 cross-sectional OLS (HC3), exclusion of influential points, exclusion of three offshore counties, and 2011–2021 two-way fixed effects (county-clustered SE, t(21)). Only the two-way fixed-effects coefficient on the share aged 65 and over for Y1289 is a filled point (p &lt; .05)." width="3600" height="2100" loading="lazy">
  <figcaption class="meta">Figure 5 | Model and sensitivity comparison of population-structure coefficients (95% confidence intervals). Only the two-way fixed-effects coefficient on the share aged 65 and over for Y1289 reaches p &lt; .05.</figcaption>
</figure>

### 4. The National 11-Year Series: Really Related, or Just Changing Together over Time?

**Question:** When the 11 years of national totals are put straight into a regression, they look related. Is that real, or is it because both numbers happen to change over time?

**What I did:** I first checked the residuals from the regression on the raw values with the Durbin–Watson statistic, the Breusch–Godfrey test, and the ACF. Then I compared models that add a linear trend, models that use first differences, and a model that uses first differences plus a linear time trend.

```r
m_d <- lm(dy ~ dx, data = dfd)
## (e) first differences + linear time trend: if a shared linear trend remains after differencing
##     (quadratic curvature in levels), adding t should change the slope noticeably
m_e <- lm(dy ~ dx + t, data = dfd)
```

**What I found:** In the regression on the raw values, the residuals had ACF(1) of about 0.58–0.60, meaning each residual tended to follow the previous year's. That is usually a sign that a time trend has not been dealt with. Results that still looked significant after adding a linear trend, or after first-differencing alone, all disappeared once the differenced model also removed the linear time trend. So the relationship that showed up at first most likely came from the way both series moved over time.

<figure>
  <img src="{{ '/images/projects/population-welfare-r-extension/fig04_national_ts_spurious_check-en.png' | relative_url }}" alt="National 11-year series check: in levels, the share aged 65 and over rises steadily while both welfare indicators fall and then rise in a U shape; after first differencing, the series still rise over time; lag-1 residual autocorrelation from simple OLS on the share aged 65 and over is near 0.6, with DW = 0.48 (p &lt; .001) for Y1289 and DW = 0.43 (p &lt; .001) for Y843." width="3300" height="2460" loading="lazy">
  <figcaption class="meta">Figure 4 | National 11-year series: shared trends and residual autocorrelation.</figcaption>
</figure>

## What This Analysis Can and Cannot Say

- All of these results are exploratory relationships at the county level. They cannot be applied directly to individuals, and they cannot be read as cause and effect or as policy effects.
- Y843 is in nominal NTD and is not adjusted for inflation with the CPI.
- Single-year results are easily affected by a few unusual counties, and county-clustered standard errors cannot rule out counties influencing each other within the same year.

<p><a href="https://github.com/Semter/taiwan-welfare-r-analysis">Full code and report on GitHub</a> · <a href="{{ '/en/projects/population-welfare-expenditure/' | relative_url }}">Original course study: Population Structure and Social Welfare Expenditure</a></p>
