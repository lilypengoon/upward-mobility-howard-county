# Upward Mobility in Howard County, Maryland

Which neighborhood characteristics are linked to upward mobility for children from low-income families? This project compares economic connectedness (friendships across class lines) and teen birth rates, both nationally and in Howard County, Maryland.

Final project for Harvard's Big Data and Economics course, Spring 2026.

## Approach

1. Convert census tract data to zip code level using population weights, then merge it with zip code social capital data.
2. Compare correlations with upward mobility, nationally and in Howard County.
3. Run regressions that add controls for poverty and race.
4. Rerun the same regressions on held-out mobility data for a separate birth cohort to see whether the patterns hold.

## Data

Mobility and social capital data come from [Opportunity Insights](https://opportunityinsights.org/data/). The data files are not included here. To run the code, these need to be in the same folder:

- `atlas.dta`
- `lockbox_atlas.dta`
- `mobility.dta`
- `zip_tracts_xwalk.dta`
- `social_capital_zip.dta`

The three map images shown at the top of the notebook are also needed.

## Limitations

- These are correlations, not causal effects.
- The Howard County sample is very small, so the national results are more reliable.

## Tools

R, tidyverse, ggplot2, modelsummary
