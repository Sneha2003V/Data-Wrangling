# Smart City Index: data wrangling and exploration

A Jupyter notebook that cleans and explores the **Smart City Index** dataset with pandas, Matplotlib and Seaborn. It shows the usual first steps of data analysis: load the data, look at it, handle missing values, and find how the scores relate to each other with charts.

## The data

`Smart_City_index_headers.csv`: 102 cities in 36 countries, one row per city.

| Column | Meaning |
|---|---|
| `Id`, `City`, `Country` | Which city |
| `Smart_Mobility`, `Smart_Environment`, `Smart_Government`, `Smart_Economy`, `Smart_People`, `Smart_Living` | Scores for six parts of a "smart city" |
| `SmartCity_Index` | Overall score |
| `SmartCity_Index_relative_Edmonton` | Overall score compared with Edmonton |

Every score column has a few gaps (4 to 7 missing values each), which is why the notebook spends time on missing data. Some column names in the file end with a space (for example `Smart_Mobility `); the notebook strips them in one step.

## What the notebook does

`Smart City Sensor Data.ipynb`, from top to bottom:

1. **Load and look**: `head()`, `tail()`, `shape`, `describe()`, `info`.
2. **Find missing values**: `isnull().sum()` per column.
3. **Handle missing values in three ways** and compare:
   - drop every row with a gap (`dropna`),
   - fill gaps with each column's mean,
   - fill per column: median for `Smart_Mobility`, most common value for `Smart_People`, 0 for the rest.
4. **Correlation**: correlation matrix of the scores and a large heatmap.
5. **Charts**: a pairplot of all scores, a bar chart per column, box plots, a histogram per numeric column, and a scatter plot for every pair of numeric columns.

## How to run

You need Python 3.11.

```bash
pip install jupyter "pandas<2" "numpy<2" matplotlib seaborn
jupyter notebook "Smart City Sensor Data.ipynb"
```

pandas is kept below version 2 because two cells use `df.drop(columns=..., axis=1)`, which pandas 2 does not accept. Removing `, axis=1` from those two lines makes it work with pandas 2.

## Tech used

Python, Jupyter, pandas, NumPy, Matplotlib, Seaborn.

## Checks

- `.github/workflows/ci.yml`: runs the whole notebook on every push, so a broken cell shows up straight away.
- `.github/workflows/security.yml`: secret scan (gitleaks).
- `PRODUCTION_CHECKLIST.md`: what is done and what is still open.

## Ideas for next steps

- Write down where the dataset comes from.
- Say which missing-value method is best for this data and why.
- Rank the cities, or group similar cities (for example with k-means), using the cleaned data.
- The notebook file is named "Sensor Data", but the data is city index scores, not sensor readings.
