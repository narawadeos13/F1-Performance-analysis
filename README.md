# Formula 1 2024 — Performance Analysis

## Objective

Explore how driver and constructor performance changed across the 2024 Formula 1 season using race-level points data. The project focuses on comparing performance across events and identifying patterns that are not visible from a single race result.

## Business and Analytical Perspective

Competitive performance is shaped by consistency as well as individual event outcomes. This analysis uses season-level comparisons to examine how constructor results varied across circuits and races.

**Capabilities demonstrated**
- Data inspection and preparation
- Wide-to-long data transformation
- Grouping and aggregation for comparative analysis
- Competitive performance comparison
- Communicating patterns through interactive visualisation

**Portfolio themes:** Competitive analysis · Performance measurement · Analytical reasoning · Data-driven insights

## Dataset

The dataset contains race-wise points scored by drivers and constructors during the 2024 season. Each race was originally represented as a separate column and was converted into an analysis-ready long format.

## Methodology

1. Loaded and inspected the dataset using Pandas.
2. Reshaped race columns into rows using `melt()`.
3. Reviewed missing values associated with non-participation.
4. Aggregated constructor performance by race using `groupby()`.
5. Compared team performance across races and examined dominance patterns.

## Key Insight

Team dominance varies across circuits rather than remaining constant throughout the season. Consistent constructor performance across multiple races plays an important role in championship outcomes.

## Tools Used

- Python
- Pandas
- Plotly

## Visual Insights

### Team Points Distribution

![Team Points Analysis](images/newplot.png)

## Possible Next Steps

- Driver consistency analysis across the season
- Time-series performance comparison
- More detailed driver-versus-constructor comparisons
- Extension to telemetry-style datasets

---

## Author

**Om Narawade** · [GitHub](https://github.com/narawadeos13) · [LinkedIn](https://www.linkedin.com/in/om-narawade-0a992a248)
