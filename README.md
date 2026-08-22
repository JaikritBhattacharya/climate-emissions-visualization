# Climate, Emissions, and Space-Activity Visualization

A multi-dataset R analysis focused on communicating long-run trends with clear, comparable graphics.

## Questions explored

- How have annual CO2 emissions evolved in the United States, India, and Pakistan since 1920?
- How do global emissions and temperature anomalies change over the same period?
- How has the annual number of objects launched into space changed by country since 2010?

## Methods

- Filter and reshape public time-series datasets with `dplyr`
- Parse dates using `lubridate`
- Compare base R and `ggplot2` visualization workflows
- Use consistent units, labels, mathematical notation, and manually controlled color scales
- Aggregate country-level emissions for categorical comparison

## Data

The `activity03/` directory contains the analysis inputs, including annual emissions, global temperature anomalies, and space-launch activity. The datasets are included for instructional use; consult their embedded metadata and original providers before using them for research.

## Run locally

```r
install.packages(c("dplyr", "ggplot2", "lubridate"))
```

The script was written in Posit Cloud and uses `/cloud/project/activity03/...` paths. Replace those paths with repository-relative paths before running locally.

## Interpretation limits

The figures are descriptive. Similar movement in global emissions and temperature anomalies is not, by itself, a causal estimate; causal attribution requires a research design that controls for additional mechanisms and confounders.
