
# Assignment 1 – Kumbh Mela Data Visualization

## Overview
This project demonstrates data generation, analysis, and visualization using Python. It uses simulated Kumbh Mela visitor data to explore daily visitor trends and city-wise participant distribution.

**Note:** All data is randomly generated for educational purposes and does not represent actual Kumbh Mela statistics.

## Objectives
- Generate random daily visitor and city-wise participant data.
- Organize and analyse data using Pandas.
- Perform descriptive statistical analysis.
- Create visualizations using Matplotlib.
- Identify the busiest day and highest-participation city.
- Export datasets and charts.

## Technologies Used
- Python
- NumPy
- Pandas
- Matplotlib
- Pathlib
- Jupyter Notebook

## Project Structure

```text
Assignment_1/
├── README.md
├── Kankan_LabAssignment1.ipynb
├── data/
│   ├── daily_visitors.csv
│   └── city_participants.csv
└── outputs/
    ├── kumbh_mela_visitors.png
    ├── kumbh_mela_participants.png
    ├── kumbh_mela_city_distribution.png
    └── kumbh_mela_dashboard.png
```

## Jupyter Notebook

Access the complete project implementation:

📓 [Open Kumbh Mela Data Visualization Notebook](Kankan_LabAssignment1.ipynb)

## Visualizations

### 1. Daily Visitor Trend – Line Plot
![Daily Visitor Trend](outputs/kumbh_mela_visitors.png)

[View Image](outputs/kumbh_mela_visitors.png)

### 2. City-wise Participant Distribution – Bar Chart
![City-wise Participants](outputs/kumbh_mela_participants.png)

[View Image](outputs/kumbh_mela_participants.png)

### 3. City-wise Distribution – Pie Chart
![City Distribution](outputs/kumbh_mela_city_distribution.png)

[View Image](outputs/kumbh_mela_city_distribution.png)

### 4. Combined Visualization Dashboard
![Kumbh Mela Dashboard](outputs/kumbh_mela_dashboard.png)

[View Dashboard](outputs/kumbh_mela_dashboard.png)

## Generated Datasets

- 📊 [Daily Visitor Dataset (CSV)](data/daily_visitors.csv)
- 📊 [City-wise Participant Dataset (CSV)](data/city_participants.csv)

## Key Insights
- Identifies the busiest and quietest days.
- Calculates average daily visitors.
- Compares participant counts across cities.
- Identifies the city with the highest participation.
- Visualizes city-wise percentage contributions.

## How to Run

1. Clone this repository.
2. Install the required libraries:

```bash
pip install numpy pandas matplotlib jupyter
```

3. Open the notebook:

```bash
jupyter notebook Kankan_LabAssignment1.ipynb
```

4. Run all cells to generate datasets and visualizations.

## Conclusion
This assignment demonstrates practical applications of NumPy, Pandas, and Matplotlib for data generation, statistical analysis, and visualization.

## Author

**Kankan Barman**  
Programme: NIC AI Training  
Assignment: 01 – Kumbh Mela Data Visualization
