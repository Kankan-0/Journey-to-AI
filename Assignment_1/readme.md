
# Assignment 1 – Kumbh Mela Data Visualization

## Overview

This project focuses on generating, analysing and visualizing simulated Kumbh Mela visitor data using Python.

The objective is to explore data visualization techniques using Matplotlib, generate random datasets using NumPy, and organise and analyse data using Pandas.

The project demonstrates how numerical data can be transformed into meaningful insights through data generation, data manipulation, statistical analysis and visualisation.

> **Note:** This project uses randomly generated simulated data for demonstration purposes. The visitor counts and city-wise participant figures do not represent actual Kumbh Mela attendance statistics.

---

## Objectives

The main objectives of this assignment are:

- Generate a random number of days and daily visitor statistics.
- Randomly generate participant counts from various cities.
- Organise generated data using Pandas DataFrames.
- Perform exploratory data analysis and descriptive statistical analysis.
- Visualize daily visitor trends using line plots.
- Compare city-wise participant distribution using bar charts.
- Represent city-wise participant percentages using pie charts.
- Create a combined visualization dashboard using Matplotlib subplots.
- Identify the busiest day and the city with the highest participant count.
- Export datasets as CSV files and visualizations as PNG images.

---

## Technologies and Libraries Used

| Technology / Library | Purpose |
|---|---|
| Python | Programming language |
| NumPy | Random data generation and numerical operations |
| Pandas | Data manipulation, DataFrames and statistical analysis |
| Matplotlib | Data visualization and chart customization |
| Pathlib | Programmatic directory and file management |
| Jupyter Notebook | Interactive development environment |

---

## Project Structure

```text
Assignment_1/
│
├── README.md
├── Kankan_LabAssignment1.ipynb
│
├── data/
│   ├── daily_visitors.csv
│   └── city_participants.csv
│
└── outputs/
    ├── kumbh_mela_visitors.png
    ├── kumbh_mela_participants.png
    ├── kumbh_mela_city_distribution.png
    └── kumbh_mela_dashboard.png
```

The `data` and `outputs` directories are created automatically by the notebook if they do not already exist.

---

## Methodology

### 1. Random Data Generation

NumPy is used to generate simulated data, including:

- Random number of days between 5 and 15.
- Daily visitor counts within a predefined range.
- Random selection of 5 to 10 unique Indian cities.
- Random participant counts for each selected city.

A random seed is used to ensure reproducibility of the generated datasets.

### 2. Data Organisation

Pandas DataFrames are used to organise the generated datasets.

Two datasets are created:

- Daily visitor statistics.
- City-wise participant statistics.

The DataFrames provide a structured format for further exploration, analysis and visualization.

### 3. Exploratory Data Analysis

The generated datasets are explored using Pandas.

The analysis includes:

- Viewing dataset records.
- Reviewing descriptive statistics like avg, mean, std.dev etc.

### 4. Data Visualization

The following visualizations are created using Matplotlib:

| Visualization | Purpose |
|---|---|
| Line Plot | Daily visitor trends |
| Bar Chart | City-wise participant comparison |
| Pie Chart | Percentage distribution of participants |
| Subplots Dashboard | Combined visualization of key statistics |

### 6. Data and Visualization Export

The generated datasets are exported as CSV files using Pandas.

All visualizations are saved as high-resolution PNG images.

Python's Pathlib library is used to create the required directories programmatically.

---

## Visualizations

### 1. Daily Visitor Trend – Line Plot

The line chart represents the variation in visitor counts over the randomly generated number of days.

The graph includes individual visitor count labels and an annotation highlighting the busiest day.

![Daily Visitor Trend](outputs/kumbh_mela_visitors.png)

[View Daily Visitor Trend](outputs/kumbh_mela_visitors.png)

### 2. City-wise Participant Distribution – Bar Chart

The bar chart compares simulated participant counts across randomly selected cities.

Individual participant counts are displayed above the bars, and the city with the highest participant count is highlighted using an annotation.

![City-wise Participant Distribution](outputs/kumbh_mela_participants.png)

[View City-wise Participant Distribution](outputs/kumbh_mela_participants.png)

### 3. City-wise Participant Distribution – Pie Chart

The pie chart represents the percentage contribution of each selected city to the total simulated participant count.

Percentage labels and a city legend are included for easier interpretation.

![City-wise Distribution Pie Chart](outputs/kumbh_mela_city_distribution.png)

[View City-wise Distribution](outputs/kumbh_mela_city_distribution.png)

### 4. Combined Visualization Dashboard

The dashboard combines multiple visualizations into a single figure using Matplotlib subplots.

It provides a consolidated view of daily visitor trends and city-wise participant distribution.

![Kumbh Mela Dashboard](outputs/kumbh_mela_dashboard.png)

[View Combined Dashboard](outputs/kumbh_mela_dashboard.png)

---

## Generated Datasets

The generated datasets are exported as CSV files using Pandas.

### 1. Daily Visitor Dataset

Contains the randomly generated daily visitor counts.

[Download Daily Visitor Dataset](data/daily_visitors.csv)

### 2. City-wise Participant Dataset

Contains the randomly selected cities and their simulated participant counts.

[Download City-wise Participant Dataset](data/city_participants.csv)

---

## Key Observations

The following observations are derived programmatically from the simulated datasets:

- Daily visitor counts vary across the generated days.
- The busiest and quietest days can be identified using maximum and minimum visitor counts.
- Average daily visitors provide an overview of the generated attendance pattern.
- Participant distribution differs across the randomly selected cities.
- The city with the highest simulated participant count can be identified through statistical analysis.
- Pie charts help understand the percentage contribution of individual cities.
- Annotated visualizations make important data points and comparisons easier to interpret.

**Note:** Actual observations and numerical findings depend on the generated dataset.

---

## Conclusion

This assignment demonstrates the use of Python for data generation, data manipulation, statistical analysis and visualization.

NumPy was used to generate random datasets, Pandas was used to structure and analyse the data, Matplotlib was used to create informative visualizations, and Pathlib was used to manage project directories and output files.

The exercise provided practical experience with:

- Random data generation using NumPy.
- DataFrames and descriptive statistics using Pandas.
- Line plots, bar charts and pie charts using Matplotlib.
- Graph annotations and customization.
- Dashboard creation using subplots.
- Exporting datasets and visualizations.
- Programmatic file and directory management.

---

## Assignment Notebook

The complete implementation, including data generation, exploratory data analysis, statistical analysis, visualizations and automated insights, is available in the Jupyter Notebook below.

[Open Assignment 1 – Kumbh Mela Data Visualization](Assignment1_KumbhMela.ipynb)

---

## Author

Kankan Barman

**Programme:** NIC AI Training

**Assignment:** 01 – Kumbh Mela Data Visualization
