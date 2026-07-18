# World Happiness Report EDA (2015-2019)

Exploratory data analysis on the World Happiness Report dataset from Kaggle, combining 5 years of country-level happiness data to find what drives happiness scores around the world.

## Problem statement

Hired as a Data Analyst, given a real-world dataset, and asked to understand the data, find patterns and trends, visualize the key insights, and write a report with 5 business or research recommendations based on the findings.

## Dataset

[World Happiness Report - Kaggle](https://www.kaggle.com/datasets/unsdsn/world-happiness)

The dataset comes as 5 separate CSVs, one per year (2015-2019), with about 155-158 countries each and a happiness score built from GDP per capita, social support, healthy life expectancy, freedom, generosity, and perceptions of corruption. Column names are inconsistent across years (e.g. `Happiness Score` vs `Score`, `Family` vs `Social support`), and only 2015/2016 include a `Region` column.

## What I did

- **Loaded and inspected** all 5 yearly files - checked shape, columns, missing values, and duplicates for each year before combining anything.
- **Cleaned and merged** them into one dataset - standardized column names across years, mapped the missing `Region` column into 2017-2019 using 2015/2016 as a reference, filled the small number of missing Region values with "Unknown" and the one missing Trust score with the overall median.
- **Answered 5 EDA questions** using groupby and correlation - top/bottom 10 countries by average happiness, regional averages, which factor correlates most with happiness, and how the global average moved year over year.
- **Built 7 charts** - bar, line, scatter, histogram, pie, heatmap, and a countplot.
- **Wrote 5 numbered insights**, each tied to a specific chart or finding.

## Key findings

- Denmark has the highest average happiness score (7.5), with Nordic and Western European countries dominating the top 10.
- Australia and New Zealand have the highest regional average; Sub-Saharan Africa has the lowest - happiness is regionally concentrated, not evenly spread.
- GDP per capita correlates most strongly with happiness score (0.79), but the scatter plot shows real exceptions at every income level.
- Global average happiness stayed roughly flat across 2015-2019 rather than trending up or down.
- Most countries fall in a moderate happiness range - very high and very low scores are the exception, not the norm.

Full write-up with all 5 insights is in the notebook.

## Tools used

Python, Pandas, Matplotlib, Seaborn, Jupyter Notebook

## Files in this repo

```
world-happiness-eda/
├── world_happiness_analysis.ipynb     # full analysis notebook (start here)
├── raw data/                          # original yearly CSVs from Kaggle
├── cleaned/                           # final merged, cleaned dataset
├── requirements.txt
└── README.md
```

## How to run it

```
pip install -r requirements.txt
jupyter notebook world_happiness_analysis.ipynb
```
