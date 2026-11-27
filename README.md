# Analysing Pharmaceutical Sales Data

Exploratory analysis of daily pharmaceutical sales (2014 onward) using Python, Pandas and Matplotlib.

## Data
Daily sales of 8 drug categories (ATC codes) from the
[Pharma Sales Data](https://www.kaggle.com/milanzdravkovic/pharma-sales-data) dataset on Kaggle.
The file used is `salesdaily.csv`. The dataset has no brand names, only ATC categories.

## Questions answered
1. Total sales quantity for each drug category
2. Highest-selling drugs
3. Top 3 drugs in January 2015, July 2016 and September 2017
4. Which drug sold most often in 2017
5. Which category has the highest average daily sales
6. Whether respiratory drugs (R03) sell more in specific months

## Key findings
- The top-selling category overall is **[ATC code]**.
- **[ATC code]** has the highest average daily sales, about **[number]** per day.
- R03 sales are highest in **[months]** and lowest in **[months]**, and the pattern is **[consistent / not consistent]** across years.

## Tools
Python, Pandas, Matplotlib, Google Colab

## Files
- `pharma_sales_analysis.ipynb`: the full analysis
- `data/salesdaily.csv`: the dataset
