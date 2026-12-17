# ParkSense: EDA of Bengaluru Parking Violations

Exploratory data analysis and visualisation of **2,98,450 parking violation records** from the Bengaluru Traffic Police (10 November 2023 to 8 April 2024).

AAT project for **Data Exploration and Visualization (23CS5PCDEV)**, Department of Computer Science and Engineering, B. M. S. College of Engineering.

| Team member | USN |
|---|---|
| Sparsh Agrawal | 1BF24CS299 |
| Sreejeeta Roy | 1BF24CS300 |
| Sudhanshu Raj | 1BF24CS303 |
| Suryansh Jha | 1BF24CS308 |

**Guide:** Prof. Vikranth B, Assistant Professor, BMSCE

![Weekday x hour heatmap](preview_heatmap.png)

## Files

| File | What it is |
|---|---|
| `ParkSense_EDA.ipynb` | The complete Google Colab notebook |
| `parking_violations.csv.gz` | Compressed copy of the dataset with the 10 columns the notebook uses (6 MB) |

Full dataset (110 MB): https://drive.google.com/file/d/1eNw-zIOuG_RG6h-DoStHjWjeAJg9FVcC/view?usp=sharing

## What the notebook does

1. **Data cleaning:** removes duplicates, handles missing values, converts timestamps from UTC to IST, splits multi-violation records and creates new features (hour, weekday, part of day, vehicle class).
2. **Bivariate analysis:** station vs vehicle class, vehicle type vs ticket outcome, weekday vs daily count, station volume vs rejection rate.
3. **Heatmaps:** weekday × hour, station × hour, station × violation type, and a correlation heatmap.
4. **Multivariate analysis:** pivot tables, bubble chart, sunburst chart and pair plot.
5. **Interactive tools:** filter explorer, Folium hotspot map, station report card, animated chart and a daily trend with a range slider.
6. **Forecasting:** ADF test, ACF/PACF plots, ARIMA and SARIMA models compared on the last 14 days.

## How to run

1. Open https://colab.research.google.com and choose **File → Upload notebook** → `ParkSense_EDA.ipynb`.
2. Click **Runtime → Run all**.
3. When the **Choose Files** button appears, upload `parking_violations.csv.gz`. Google Drive access is not needed.

## Key findings

- 39% of violations are booked between 8 AM and 12 PM; very few are booked after 3 PM.
- Wrong parking and no parking make up 87% of all violations.
- Two-wheelers are 46% of booked vehicles.
- Five of 54 police stations record 41% of all violations, led by Upparpet.
- 30.1% of checked tickets are rejected, and 33,879 vehicles were booked more than once.
- ARIMA(3,1,3) forecasts daily violations with 18.7% error; SARIMA also captures the weekly cycle (Sunday busiest, Monday quietest).

## Tools

Python, Google Colab, pandas, NumPy, Matplotlib, Seaborn, Plotly, Folium, ipywidgets and statsmodels.
