# India Unemployment Analysis

## Project Overview

This project analyzes unemployment trends in India using Python and
data analysis techniques.

The main objective is to explore unemployment patterns across different
regions, time periods, rural and urban areas, and the COVID-19 period.

The project demonstrates a complete data analysis workflow including:

- Data loading
- Data cleaning
- Exploratory Data Analysis (EDA)
- Statistical analysis
- Time-series analysis
- Correlation analysis
- Outlier detection
- Data visualization
- Interpretation of findings

---

## Objectives

1. Analyze unemployment trends over time.
2. Compare unemployment rates across Indian regions.
3. Compare rural and urban unemployment.
4. Analyze unemployment changes during the COVID-19 period.
5. Investigate the relationship between employment and unemployment.
6. Investigate the relationship between labour participation and unemployment.
7. Identify and investigate extreme unemployment observations.
8. Present findings through clear visualizations.

---

## Technologies Used

- Python 3
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- VS Code
- Git / GitHub

---

## Datasets

### 1. Main Unemployment Dataset

File:

`Unemployment in India.csv`

Important variables:

- Region
- Date
- Frequency
- Estimated Unemployment Rate (%)
- Estimated Employed
- Estimated Labour Participation Rate (%)
- Area

### 2. COVID-19 Unemployment Dataset

File:

`Unemployment_Rate_upto_11_2020.csv`

This dataset contains unemployment information covering the
COVID-19 period in 2020.

---

## Project Workflow

```text
Data Collection
      ↓
Data Loading
      ↓
Data Understanding
      ↓
Data Cleaning
      ↓
Exploratory Data Analysis
      ↓
Statistical Analysis
      ↓
Data Visualization
      ↓
Correlation Analysis
      ↓
Outlier Investigation
      ↓
Final Findings
      ↓
Conclusion
Data Cleaning

The main dataset initially contained:

768 rows
7 columns
28 rows containing missing values

After cleaning:

740 valid rows remained
Missing values were removed
Date values were converted to datetime format
Column names were standardized
Data types were checked

The COVID dataset contained:

267 rows
9 columns

The data was inspected and prepared for analysis before visualization.

Exploratory Data Analysis
Overall Unemployment

Mean unemployment rate:

11.79%

Median unemployment rate:

8.35%

Regional Differences

Highest average unemployment:

Tripura — 28.35%

Lowest average unemployment:

Meghalaya — 4.80%

Rural vs Urban
Area	Average Unemployment
Urban	13.17%
Rural	10.32%

Urban unemployment was approximately 2.84 percentage points higher
than rural unemployment in this dataset.

2019 vs 2020
Year	Average Unemployment
2019	9.40%
2020	15.10%

The average unemployment rate increased by 5.70 percentage points
from 2019 to 2020.

COVID-19 Analysis

The COVID-specific dataset covers:

January 2020 to October 2020

Average unemployment during this period:

12.24%

The strongest increase occurred around April and May 2020.

Month	Average Unemployment
March 2020	10.78%
April 2020	22.24%
May 2020	23.24%
June 2020	10.91%

The highest COVID-period unemployment rate was:

May 2020 — 23.24%

The unemployment rate then declined substantially after the April-May
peak.

Employment vs Unemployment

A Pearson correlation analysis was performed to investigate the
relationship between estimated employment and unemployment rate.

The exact correlation result is available in the Jupyter Notebook.

Correlation represents association and should not automatically be
interpreted as causation.

Labour Participation vs Unemployment

The Pearson correlation coefficient was:

0.0026

This is extremely close to zero and indicates essentially no linear
relationship between labour participation rate and unemployment rate
in this dataset.

Outlier Analysis

The Interquartile Range (IQR) method was used to identify unusually
high or low unemployment observations.

Results:

Total observations: 740
Number of detected outliers: 35
Percentage of observations: 4.73%
Upper outlier boundary: 32.73%

Several extreme observations were concentrated around April and May
2020.

These observations were not automatically removed because an extreme
value is not necessarily a data error.

Visualizations

The project includes visualizations for:

Unemployment rate over time
Average unemployment by region
Rural vs urban unemployment
COVID-19 unemployment trend
COVID-19 unemployment by region
Employment vs unemployment
Labour participation vs unemployment
Unemployment outlier analysis
2019 vs 2020 unemployment comparison
COVID-19 impact comparison

All generated visualizations are stored in the output directory.

Key Findings
The overall mean unemployment rate was 11.79%.
There were substantial differences in unemployment across regions.
Tripura had the highest average unemployment rate at 28.35%.
Meghalaya had the lowest average unemployment rate at 4.80%.
Urban unemployment averaged 13.17%, compared with 10.32%
in rural areas.
Average unemployment increased from 9.40% in 2019 to
15.10% in 2020.
The strongest COVID-era unemployment increase occurred during
April and May 2020.
The COVID-period unemployment peak was 23.24% in May 2020.
Labour participation and unemployment had a correlation of
approximately 0.0026.
Extreme unemployment observations were concentrated around the
COVID period.
Limitations
Dataset limitations

The analysis uses pre-existing datasets rather than primary data
collected directly by the researchers.

Causality limitations

The analysis identifies patterns and associations but does not prove
that COVID-19 or another individual factor directly caused a specific
change in unemployment.

Time limitations

The COVID-specific dataset covers January 2020 to October 2020 and
does not represent the entire pandemic period.

Outlier limitations

Outliers were identified statistically but were not independently
verified against external official sources.

Correlation limitations

Pearson correlation measures linear relationships. A correlation near
zero does not prove that two variables have no relationship of any
kind.

Conclusion

This project demonstrates how Python-based data analysis can be used to
study real-world unemployment patterns.

The analysis identified substantial regional differences, differences
between rural and urban areas, and a sharp unemployment increase during
the COVID-19 period.

The project demonstrates the importance of combining data cleaning,
exploratory analysis, statistical methods, and visualization when
working with real-world datasets.

It also demonstrates an important principle of data science:

Observed correlations and patterns should not automatically be
interpreted as causal relationships.

Project Structure
CodeAlpha_Internship/
│
├── data/
│   ├── Unemployment in India.csv
│   └── Unemployment_Rate_upto_11_2020.csv
│
├── output/
│   ├── unemployment_rate_over_time.png
│   ├── unemployment_by_region.png
│   ├── rural_vs_urban_unemployment.png
│   ├── covid_unemployment_trend.png
│   ├── covid_unemployment_by_region.png
│   ├── employment_vs_unemployment.png
│   ├── labour_participation_vs_unemployment.png
│   ├── unemployment_rate_outliers.png
│   ├── unemployment_2019_vs_2020.png
│   └── covid_impact_comparison.png
│
├── unemployment_analysis.ipynb
├── README.md
└── venv/
How to Run
1. Open the project

Open the CodeAlpha_Internship folder in VS Code.

2. Activate the virtual environment

On macOS/Linux:

source venv/bin/activate
3. Open the Jupyter Notebook

In VS Code, open:

unemployment_analysis.ipynb

4. Select the Python kernel

Select the Python 3.13 kernel that you successfully used for this
project in VS Code/Jupyter.

5. Run the notebook

Execute the cells from top to bottom.

Author

Muhammad Emmaduddin

BS Computer Science
The Islamia University of Bahawalpur

Project Type

Data Science / Exploratory Data Analysis


