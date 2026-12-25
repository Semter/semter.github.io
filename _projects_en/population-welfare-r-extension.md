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

## Overview and Study Boundary

Using public DGBAS data for Taiwan's 22 counties and cities from 2011 to 2021, this project independently reconstructs and extends an undergraduate class study in R, with emphasis on measurement, model diagnostics, and limits of inference. Because the class report never defined its "welfare rate," the analysis uses two officially defined outcomes: Y1289, social-welfare expenditure as a share of total expenditure, and Y843, net social-welfare expenditure per capita (nominal NTD, not CPI-deflated). In 2011, municipalities' Y1289 averaged about 9.4 percentage points above non-municipalities; the gap narrowed in 2016 and 2021 and was not significant after Holm adjustment. For Y843, the 95% confidence intervals for the group difference included zero in all three years. In cross-sectional regressions with n = 22, Lienchiang County had leverage of 0.83–0.87, and excluding Taipei City and Lienchiang County reduced the adjusted R² of the 2021 Y843 model from 0.62 to 0.08. Level regressions on the 11-year national series showed strong positive residual autocorrelation. Results that appeared significant after adding a linear trend or first-differencing all disappeared once a linear time trend was added to the differenced model (6 specifications, p = .585–.963), consistent with shared nonlinear time patterns.

This is an **independent, reproducible R extension** built from official DGBAS public data. It is **not** a reproduction of the original three-person JASP course report, and it does not claim that its values match the course results. See the original course study: [Population Structure and Social Welfare Expenditure]({{ '/en/projects/population-welfare-expenditure/' | relative_url }}).

<p><a href="https://github.com/Semter/taiwan-welfare-r-analysis">Full reproducible code and report on GitHub</a></p>

## Data Provenance and Cleaning Pipeline

| Item | Detail |
|---|---|
| Source | DGBAS county and city indicator query system (post-restructuring county/city definitions), 2011–2021 |
| Coverage | 10 indicators × 11 years × 23 areas (national total + 22 counties and cities) = 2,530 observations; 0 missing values, 0 duplicate keys |
| Raw file | Original query-result HTML, SHA-256 `73083c13…01e4a`, unchanged before and after cleaning |
| Y1289 | Social-welfare expenditure as a share of total expenditure (%) |
| Y843 | Net social-welfare expenditure per capita (NTD per person), **nominal, not CPI-deflated** |

Key cleaning steps:

- The full data table `table#dataTable` in the raw HTML is parsed directly. An unverified parse file is used only for cross-checking; all 2,530 keys and values match.
- County and city names are standardized (a leading 「台」 becomes 「臺」). The raw HTML already uses 「臺」, so 0 names were changed.
- Municipality status follows the historical definition: 5 municipalities in 2011–2014, and 6 after Taoyuan's upgrade in 2015. A sensitivity check treats Taoyuan as a municipality in 2011.
- Checks cover the sum of the three age shares, the female population share, and the national total against the sum of the 22 counties and cities.

```r
doc <- xml2::read_html(RAW_HTML, encoding = "UTF-8")
tbl <- rvest::html_element(doc, "table#dataTable")   # 頁面中隱藏的完整資料表（warehouse）
```

```r
muni_flag <- function(place, year) place %in% MUNI5 | (place == "桃園市" & year >= 2015L)
```

## Statistical Methods and Key R Code

| Analysis | Method |
|---|---|
| Municipalities vs. non-municipalities (2011, 2016, 2021) | Welch t-test with 95% confidence intervals and effect sizes; Holm adjustment across years; 2011 Taoyuan sensitivity check |
| Quartile groups of population shares | Welch ANOVA + Games–Howell; Holm/BH adjustment across the 15 ANOVAs for each outcome |
| County cross-sectional multiple regression (n = 22) | Age share 15–64 as the compositional reference, with VIF checks; HC3 robust standard errors; leverage and Cook's distance; sensitivity checks excluding influential points and offshore counties |
| Panel (22 counties × 11 years) | Two-way fixed effects + county-clustered robust standard errors (Arellano HC1), with p-values and 95% CIs from t(G−1); municipality status not included |
| National 11-year series | DW, Breusch–Godfrey, and ACF for level OLS; comparison with a linear trend, first differences, and first differences + linear time trend |

County-clustered standard errors for the two-way fixed-effects model, and the national-series specification with first differences plus a linear time trend:

```r
vc_cl <- plm::vcovHC(fe, type = "HC1", cluster = "group")
G <- length(unique(panel$place)); dfree <- G - 1   # 小群聚數：p 值與 95% CI 都以 t(G − 1) 為準
```

```r
m_d <- lm(dy ~ dx, data = dfd)
## (e) 一階差分 + 線性時間趨勢：差分後若仍有共同的線性時間趨勢（水準值的二次曲率），加入 t 後斜率應明顯改變
m_e <- lm(dy ~ dx + t, data = dfd)
```

## Key Empirical Findings and Diagnostics

| Analysis | Result |
|---|---|
| Y1289, municipalities − non-municipalities, 2011 | Mean difference +9.43 percentage points (about 9.4), 95% CI [6.13, 12.72], p < .001, Holm p < .001 |
| Y1289, municipalities − non-municipalities, 2016 and 2021 | +2.01 and +2.49 percentage points; Holm-adjusted p = .107 in both years, not below .05 |
| Y843, municipalities − non-municipalities, 2011, 2016, 2021 | p = .185, .778, .418; the 95% CIs for the group difference included 0 in all three years |
| Cross-sectional regression leverage | Lienchiang County hᵢᵢ = 0.870 (2011), 0.827 (2016), 0.855 (2021), i.e. 0.83–0.87 |
| Y843 cross-sectional regression, 2021 | Main-model adjusted R² = 0.623; after excluding Taipei City and Lienchiang County, 0.085 (0.62 → 0.08) |
| Two-way fixed effects, Y1289 | Coefficient on the share aged 65+ = −1.57 (−1.566), county-clustered SE 0.544, t(21), p = .009, 95% CI [−2.70, −0.43] |
| Two-way fixed effects, Y843 | No coefficient in the main model reached .05 with county-clustered SE |
| National level OLS | DW = 0.41–0.50; residual ACF(1) ≈ 0.58–0.60, strong positive autocorrelation |
| National first differences + linear time trend | 6 specifications, p = .585–.963, none below .05 |

## Selected Figures

<figure>
  <img src="{{ '/images/projects/population-welfare-r-extension/fig01_county_distribution_outliers.png' | relative_url }}" alt="Box plots: distributions of Y1289, social-welfare expenditure as a share of total expenditure, and Y843, net social-welfare expenditure per capita, for municipalities and non-municipalities in 2011, 2016, and 2021. Municipalities' Y1289 is clearly higher in 2011; Lienchiang County is a high outlier on Y843; Taoyuan City is labeled in the non-municipality group in 2011." width="3300" height="2160" loading="lazy">
  <figcaption class="meta">Figure 1 | Distribution of county social-welfare expenditure indicators: municipalities and non-municipalities (2011, 2016, 2021). Y843 is in nominal NTD, not CPI-deflated. Figure labels are in Chinese.</figcaption>
</figure>

<figure>
  <img src="{{ '/images/projects/population-welfare-r-extension/fig02_eleven_year_trends.png' | relative_url }}" alt="Line charts: 2011–2021 trajectories of Y1289, Y843, and the population share aged 65 and over for the 22 counties and cities and the national total, with municipality, non-municipality, and county means. The share aged 65 and over rises in every county and city." width="3600" height="1680" loading="lazy">
  <figcaption class="meta">Figure 2 | Eleven-year trajectories for the 22 counties and cities and the national total (2011–2021). The national total is an official aggregate, not the county mean. Figure labels are in Chinese.</figcaption>
</figure>

<figure>
  <img src="{{ '/images/projects/population-welfare-r-extension/fig04_national_ts_spurious_check.png' | relative_url }}" alt="National 11-year series check: in levels, the share aged 65 and over rises steadily while both welfare indicators fall and then rise in a U shape; after first differencing, the series still rise over time; lag-1 residual autocorrelation from simple OLS on the share aged 65 and over is near 0.6, with DW = 0.48 (p &lt; .001) for Y1289 and DW = 0.43 (p &lt; .001) for Y843." width="3300" height="2460" loading="lazy">
  <figcaption class="meta">Figure 4 | National 11-year series: shared trends and residual autocorrelation (n = 11). Figure labels are in Chinese.</figcaption>
</figure>

<figure>
  <img src="{{ '/images/projects/population-welfare-r-extension/fig05_model_sensitivity_forest.png' | relative_url }}" alt="Forest plot: coefficients and 95% confidence intervals for population-structure variables on Y1289 and Y843, comparing 2021 cross-sectional OLS (HC3), exclusion of influential points, exclusion of three offshore counties, and 2011–2021 two-way fixed effects (county-clustered SE, t(21)). Only the two-way fixed-effects coefficient on the share aged 65 and over for Y1289 is a filled point (p &lt; .05)." width="3600" height="2100" loading="lazy">
  <figcaption class="meta">Figure 5 | Model and sensitivity comparison of population-structure coefficients (95% confidence intervals). Figure labels are in Chinese.</figcaption>
</figure>

## Methodological Limitations

All findings are exploratory ecological (county-level) associations. They cannot be generalized to individuals or interpreted as causal or policy effects, and this project does not reproduce the earlier JASP class project. Y843 is in nominal NTD and is not CPI-deflated. The cross-sectional sample has only 22 counties and is sensitive to a few high-leverage counties. The panel has only 22 clusters, and cross-sectional dependence cannot be ruled out. Municipality status changed during the study period only through Taoyuan's upgrade in 2015, so it is not used for inference in the two-way fixed-effects models. The national series covers only 11 years, leaving 10 observations after first-differencing.

<p><a href="https://github.com/Semter/taiwan-welfare-r-analysis">Full reproducible code and report on GitHub</a> · <a href="{{ '/en/projects/population-welfare-expenditure/' | relative_url }}">Original course study: Population Structure and Social Welfare Expenditure</a></p>
