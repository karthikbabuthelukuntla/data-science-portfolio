---
title: Karthik Babu Thelukuntla
description: Data Science Portfolio · CISC7204, University of Macau
---

# Karthik Babu Thelukuntla

I'm a student in **CISC7204 Data Science** at the University of Macau. I like taking messy public datasets, cleaning them carefully, and turning them into clear, reproducible answers to real questions. This portfolio collects that work.

## Technical skills

| Area | Tools |
|---|---|
| Programming | Python |
| Data wrangling | pandas, SQL |
| Big data | PySpark |
| Visualisation | matplotlib |
| Version control and publishing | Git, GitHub, GitHub Pages |

## Project showcase

### World Happiness 2015–2019: Change, Movers and Associated Factors

**Status:** Completed

**Research question:** How did national happiness scores change from 2015 to 2019, which countries changed the most, and how did the factors associated with happiness compare across years and regions?

**Data:** World Happiness Report 2015–2019 (Gallup World Poll / UN SDSN), from Kaggle, CC0 license. Five yearly files with different column and country names were combined using a documented column map and a country-name mapping table.

![Top 10 improvers and decliners in happiness score, 2015 vs 2019](images/top_changes_2015_2019.png)

**Findings:**
- On the 146 countries present in all five years, the mean happiness score rose slightly, from **5.418 (2015) to 5.497 (2019)**.
- Of 152 countries present in both 2015 and 2019, **80 improved and 72 declined**. Benin gained the most (**+1.543**) and Venezuela fell the most (**−2.103**).
- GDP per capita, social support and healthy life expectancy had the strongest associations with the score every year (r = 0.724 to 0.812). Generosity had the weakest, and its correlation fell from 0.180 to 0.076.
- Central and Eastern Europe gained the most of any region (+0.229). Latin America and the Caribbean fell (−0.184).

![Global mean and median happiness score by year, 2015-2019, with a dotted 2015 baseline](images/global_score_by_year.png)

**Improvement after peer review:** A classmate pointed out that the trend chart made readers compare the numbers themselves to see how much happiness changed. I added a grey dotted line at the 2015 mean (5.418). Now the rise to 5.497 in 2019, and the small 2016 dip below the 2015 level, are visible at a glance.

**Limitation:** The factor columns are the report's *estimated contributions* to each score, not independent measurements, so the results describe associations, not causes.

**Code, data and full write-up:** [github.com/karthikbabuthelukuntla/data-science-project](https://github.com/karthikbabuthelukuntla/data-science-project)
