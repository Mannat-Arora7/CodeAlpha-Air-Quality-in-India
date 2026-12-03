# Air Quality in India: What Drives Pollution, Where and When?

> **CodeAlpha Data Analytics Internship | Task 2: Exploratory Data Analysis**

An exploratory analysis of daily air quality data from **26 Indian cities (Jan 2015 to Jul 2020)**. The project cleans the raw data, studies city-level and seasonal patterns, identifies the pollutants most linked to the Air Quality Index (AQI), compares air quality during the 2020 COVID-19 lockdown with 2019, and tests statistically whether Delhi's winter pollution is higher than its monsoon pollution.

---

## Table of Contents
- [Business Problem](#business-problem)
- [Dataset](#dataset)
- [Why Only `city_day.csv`?](#why-only-city_daycsv)
- [Questions Answered](#questions-answered)
- [Data Cleaning](#data-cleaning)
- [Key Findings](#key-findings)
- [Visualizations](#visualizations)
- [Tools and Skills](#tools-and-skills)
- [Project Structure](#project-structure)
- [How to Run](#how-to-run)
- [Author](#author)

---

## Business Problem
Air pollution in India is not the same everywhere or at every time of year. Understanding **where**, **when** and **which pollutants** matter most helps focus attention on the cities, seasons and pollution sources that need it.

## Dataset
- **Source:** [Air Quality Data in India (2015 - 2020)](https://www.kaggle.com/datasets/rohanrao/air-quality-data-in-india) on Kaggle, published by rohanrao
- **File used:** `city_day.csv`
- **Size:** 29,531 rows and 16 columns
- **Coverage:** 26 cities, 1 Jan 2015 to 1 Jul 2020
- **Main columns:** `City`, `Date`, pollutants (`PM2.5`, `PM10`, `NO`, `NO2`, `NOx`, `NH3`, `CO`, `SO2`, `O3`, `Benzene`, `Toluene`, `Xylene`), `AQI`, `AQI_Bucket`

## Why Only `city_day.csv`?
The Kaggle dataset also includes station-level and hourly files (`station_day.csv`, `station_hour.csv`, `city_hour.csv`, `stations.csv`). This project uses **only `city_day.csv`**, by design:

- **It matches the research questions.** Every question in this project (city ranking, Delhi's trend, seasonality, lockdown impact, winter vs monsoon) is at the **city and day** level, which is exactly what this file provides.
- **It keeps the analysis consistent.** Working at one level of detail avoids mixing records at different granularities (city, station and hour) in a single analysis.
- **It keeps the project focused and reproducible.** The hourly and station files are much larger, and they would add complexity without helping to answer these questions.

The station-level and hourly files would be a good extension, for example to compare monitoring stations within Delhi or to study pollution by hour of the day.

## Questions Answered
1. Which cities have the worst air quality?
2. How has Delhi's air quality changed over the years, and in which months is it worst?
3. How strong is the seasonal pattern across cities?
4. Which pollutants are most strongly linked to the AQI?
5. Did the COVID-19 lockdown (Mar to Jun 2020) improve air quality?
6. Is the winter vs monsoon difference in Delhi statistically significant?

## Data Cleaning
The raw data had many missing values, so cleaning was a major part of the project. Every step was recorded in a cleaning log (`cleaning_log.csv`).

| Step | Issue found | Action | Result |
|---|---|---|---|
| 1 | Duplicate City + Date rows | Checked and dropped duplicates | 0 found |
| 2 | Negative pollutant or AQI values (impossible) | Checked and set to missing | 0 found |
| 3 | Columns with more than 50% missing values | Dropped the column | `Xylene` dropped (61.3% missing) |
| 4 | Short gaps in pollutant readings | Interpolated gaps of up to 3 days within each city; longer gaps were left as they are, to avoid inventing data | 6,298 values filled |
| 5 | Rows with no AQI (the main variable) | Dropped these rows | 4,681 rows removed |
| 6 | Missing AQI categories | Rebuilt `AQI_Bucket` from AQI using the CPCB ranges | Applied to all rows |
| 7 | Outliers in PM2.5 | Kept them, since extreme values reflect real pollution spikes rather than errors | No rows removed |

**Final dataset:** 24,850 rows (from 29,531).

Other checks: missing values were audited before and after cleaning, and data coverage was checked city by city, since cities start reporting on different dates.

## Key Findings
- **Most and least polluted cities:** Ahmedabad had the highest average AQI (**452**) and Aizawl the lowest (**35**). Delhi (259) and Patna (241) were also among the worst three cities.
- **Delhi over time:** Delhi's average AQI declined from about **297 in 2015** to about **182 in 2020** (2020 data runs only to July).
- **Seasons:** Winter (**221**) and post-monsoon (**216**) had the highest average AQI across cities, followed by summer (148) and monsoon (**116**).
- **Pollutants:** **PM10 (0.80)**, **CO (0.68)** and **PM2.5 (0.66)** showed the strongest correlation with AQI. Correlation does not imply causation, and PM10 and PM2.5 are also inputs to the AQI calculation.
- **COVID-19 lockdown:** Between 25 Mar and 30 Jun, average AQI was lower in 2020 than in 2019 in **19 of 20 cities**, with a median change of **-29.4%**. This shows an association with the lockdown period, not proof that the lockdown alone caused the drop, since weather also affects pollution.
- **Hypothesis test (Mann-Whitney U, one-sided):** Delhi's winter AQI is significantly higher than its monsoon AQI (median **340 vs 142**, p < 0.001). A randomly chosen winter day has a higher AQI than a randomly chosen monsoon day about **94%** of the time.
- **Weekday vs weekend:** The difference in average AQI across days of the week was small (about 6.6 AQI points).

## Visualizations
> Charts are saved in the `images/` folder. Update the file names below if yours differ.

| Average AQI by city | Delhi trend and monthly pattern |
|---|---|
| ![City AQI](images/04_city_average_aqi.png) | ![Delhi](images/05_delhi_trend_and_months.png) |

| City and month heatmap | Lockdown change (2020 vs 2019) |
|---|---|
| ![Heatmap](images/08_city_month_heatmap.png) | ![Lockdown](images/13_lockdown_change.png) |

## Tools and Skills
- **Language:** Python
- **Libraries:** Pandas, NumPy, Matplotlib, Seaborn, SciPy
- **Skills:** Data cleaning, data quality auditing, feature engineering, exploratory data analysis, data visualization, hypothesis testing

## Project Structure
```
CodeAlpha_EDA/
├── Air_Quality_in_India_Python_Project.ipynb   # Main notebook (analysis and charts)
├── city_day.csv                                # Dataset (from Kaggle)
├── city_day_cleaned.csv                        # Cleaned dataset
├── cleaning_log.csv                            # Record of every cleaning step
├── images/                                     # Saved charts
└── README.md
```

## How to Run
1. Clone this repository:
   ```bash
   git clone https://github.com/<your-username>/CodeAlpha_EDA.git
   cd CodeAlpha_EDA
   ```
2. Install the libraries:
   ```bash
   pip install pandas numpy matplotlib seaborn scipy jupyter
   ```
3. Make sure `city_day.csv` is in the same folder as the notebook. You can download it from the [Kaggle dataset page](https://www.kaggle.com/datasets/rohanrao/air-quality-data-in-india).
4. Open `Air_Quality_in_India_Python_Project.ipynb` in Jupyter Notebook or Google Colab and run all cells.

## Author
**[Your Name]**
Data Analytics Intern at CodeAlpha

- LinkedIn: [your LinkedIn profile link]
- GitHub: [your GitHub profile link]

---
*This project was completed as part of the CodeAlpha Data Analytics Internship.*
