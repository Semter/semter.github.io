---
layout: single
title: Population Structure and Social Welfare Expenditure
heading: Population Structure and Social Welfare Expenditure
subtitle: Communication Statistics course project | JASP
description: "A communication statistics course group study using county/city and national data from 2011 to 2021 (ROC years 100–110), with t-tests, one-way ANOVA, and simple linear regression, followed by a 2026 methods review and summary-statistic reanalysis."
semester: Sophomore fall; methods review in October 2026 and summary-statistic reanalysis in December 2026
category: Statistics course research (group project)
status: Completed; includes a methods review and summary-statistic reanalysis
role: Report integration; contributed to data collection, data organization, analysis, interpretation of results, and writing
tools: [JASP]
summary: Using county/city data for 2011, 2016, and 2021 (ROC years 100, 105, and 110) and national data for 2011–2021, this study examines differences and linear associations involving population-structure groups, special-municipality status, and a social-welfare-expenditure indicator.
featured: true
order: 1
permalink: /en/projects/population-welfare-expenditure/
published: true
lang: en
translation_url: /projects/population-welfare-expenditure/
author_profile: true
excerpt: "Using county/city data for 2011, 2016, and 2021 (ROC years 100, 105, and 110) and national data for 2011–2021, this study examines differences and linear associations involving population-structure groups, special-municipality status, and a social-welfare-expenditure indicator."
---

## Project Summary

A three-person group project for a communication statistics course. Using county/city data for 2011, 2016, and 2021 (ROC years 100, 105, and 110; sample sizes 22, 21, and 21) and national data for 2011–2021 (11 annual observations), the study applied t-tests, one-way ANOVA, and simple linear regression to examine differences and linear associations involving special-municipality status, population-structure groups, and a social-welfare-expenditure indicator. The original output was reviewed in October 2026, and in December 2026 Welch tests, Games–Howell comparisons, and multiple-comparison corrections were recalculated from summary statistics preserved in screenshots.

The original report labeled the dependent variable as a social-welfare-expenditure ratio and as "Welfare rate," but the available materials do not state its numerator, denominator, or unit. Values are therefore presented on the original indicator scale.

## Individual Role and Methods

- **Individual role**: Integrated the three-person group report; contributed to data collection, data organization, analysis, interpretation of results, and writing. In October 2026, rechecked the t-test, ANOVA, and regression output and documented issues involving group ordering, group labels, effect sizes, multiple comparisons, and time trends.
- **Methods**: The original course analysis used JASP. The December reanalysis was limited to the sample sizes, means, standard deviations, and regression summary statistics preserved in screenshots.

## Key Findings

- **Special vs. non-special municipalities**: The original Student's t-test p-values were .222, .088, and .055; none reached .05. The variance ratios were 324, 22, and 7.6; with Welch's t-test and Holm correction, the p-values were .054, .016, and .016. The mean difference did not increase year by year, so the results do not support a widening gap; the special-municipality group contained only 5–6 counties/cities, so the results are exploratory.
- **ANOVA by population-share group**: Six population shares were each split into four groups, for 18 omnibus tests. After Holm correction across 18 Welch ANOVAs, only the 2021 disability-population grouping remained significant (corrected p = .041).
- **National simple linear regressions**: The shares aged 0–14 and 15–64 were negatively associated with the indicator, and the share aged 65 and over positively. The three age shares sum to about 100%, so the three models are not three independent effects; 11 years of data cannot separate population-composition associations from a shared time trend, and no causal interpretation is made.
- **Data review**: Labels in the 2021 older-adult grouping summary table were rotated and misassigned, so the related statements about changes over time were withdrawn. The 2016 and 2021 samples were each missing one special municipality, and the identity of the missing unit was not recorded.

<figure>
  <img src="{{ '/images/projects/population-welfare-expenditure/fig1-ttest-mean-difference.svg' | relative_url }}" alt="Bar chart: for 2011, 2016, and 2021, the mean differences in the social-welfare-expenditure indicator between non-special municipalities and special municipalities were 1.621, 0.806, and 1.113, respectively, and the original Student's t-test p-values were .222, .088, and .055; the unit of the original indicator remains to be verified." width="1280" height="1200" loading="lazy">
  <figcaption class="meta">Figure 1 | Mean differences and p-values from the original course Student's t-tests (redrawn from summary values; figure labels are in Chinese).</figcaption>
</figure>

<figure>
  <img src="{{ '/images/projects/population-welfare-expenditure/fig2-anova-significance-matrix.svg' | relative_url }}" alt="Matrix chart of one-way ANOVA omnibus tests for six population-share groupings: in 2011 none was significant; in 2016 the disability grouping had p = .015 and the older-adult grouping p = .005; in 2021 the disability grouping had p below .001 and the older-adult grouping p = .022." width="1280" height="1240" loading="lazy">
  <figcaption class="meta">Figure 2 | Original course ANOVA omnibus-test results (redrawn from summary values; figure labels are in Chinese).</figcaption>
</figure>

<figure>
  <img src="{{ '/images/projects/population-welfare-expenditure/fig3-regression-r2-direction.svg' | relative_url }}" alt="Bar chart: in three separately estimated simple linear regressions using national data from 2011 to 2021, the slopes for the population shares aged 0–14 and 15–64 were negative, with R² values of .727 and .947, respectively; the slope for the share aged 65 and over was positive, with R² = .904; all three p-values were below .001." width="1280" height="1120" loading="lazy">
  <figcaption class="meta">Figure 3 | Original course regression results (redrawn from summary values; figure labels are in Chinese).</figcaption>
</figure>

For a later independent, reproducible R extension based on official DGBAS public data for 2011–2021, see [Population Structure and Social Welfare Expenditure: Reproducible R Extension]({{ '/en/projects/population-welfare-r-extension/' | relative_url }}).

## Status and Limitations

- An academic course group project, not a commissioned policy study.
- County/city-level raw values, group assignments, and the national year-by-year series were not retained, so normality, outliers, and autocorrelation cannot be checked; the indicator formula and unit have not been fully verified.
- The reanalysis used summary statistics rounded to three decimal places, so the values are approximate.
- The results are exploratory group differences and linear associations; they do not constitute evidence of policy effects.
