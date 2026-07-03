# 🌍 Exploratory Data Analysis of India's Air Quality Index (AQI) (April 2022 – April 2025)

A comprehensive Exploratory Data Analysis (EDA) project that investigates air quality trends across India using Air Quality Index (AQI) data collected between **April 2022 and April 2025**. The project applies data cleaning, statistical analysis, and visualization techniques to uncover pollution patterns, identify the most affected regions, analyze dominant pollutants, and study seasonal changes in air quality.

---

## 📌 Project Objectives

This project aims to:

- Analyze the overall distribution of AQI values across India.
- Compare air quality categories and pollution severity.
- Identify the most polluted and cleanest cities.
- Compare average AQI across different states.
- Determine the most frequently reported air pollutants.
- Study monthly and seasonal AQI trends.
- Demonstrate a complete exploratory data analysis workflow using Python.

---

## 📊 Dataset

**Source:** Kaggle – India Air Quality Dataset

The dataset contains air quality observations collected from monitoring stations across India, including:

- Date
- State
- Area (City)
- AQI Value
- Air Quality Status
- Prominent Pollutants
- Number of Monitoring Stations

---

## 📈 Analysis Performed

The notebook includes:

- ✅ Data Loading and Inspection
- ✅ Data Cleaning and Preprocessing
- ✅ Missing Value Analysis
- ✅ Descriptive Statistics
- ✅ AQI Distribution Analysis
- ✅ Air Quality Category Distribution
- ✅ Top 10 Most Polluted Cities
- ✅ Top 10 Cleanest Cities
- ✅ States with Highest Average AQI
- ✅ Most Frequently Reported Individual Pollutants
- ✅ Monthly AQI Trend Analysis
- ✅ Key Insights and Conclusion

---

# 📷 Visualizations

## AQI Distribution

![AQI Distribution](images/aqi_distribution.png)

---

## Air Quality Categories

![Air Quality Categories](images/air_quality_categories.png)

---

## Top 10 Most Polluted Cities

![Most Polluted Cities](images/most_polluted_cities.png)

---

## Top 10 Cleanest Cities

![Cleanest Cities](images/cleanest_cities.png)

---

## States with Highest Average AQI

![Highest AQI States](images/highest_aqi_states.png)

---

## Most Frequently Reported Pollutants

![Most Frequent Pollutants](images/most_frequent_pollutants.png)

---

## Monthly AQI Trend

![Monthly AQI Trend](images/monthly_aqi_trend.png)

---

# 🔍 Key Findings

- PM10 and PM2.5 are the dominant air pollutants across India.
- Delhi records the highest average AQI among all states and union territories in the dataset.
- Byrnihat is the most polluted city on average, while Tirunelveli records the cleanest air.
- Air quality consistently worsens during the winter months and improves significantly during the monsoon season.
- Most AQI observations fall within the Moderate and Satisfactory categories.

---

# 🛠️ Tech Stack

- Python
- Pandas
- NumPy
- Matplotlib
- Jupyter Notebook

---

# 📁 Repository Structure

```
air-quality-analysis/
│
├── data/
│   └── aqi.csv
│
├── notebook/
│   └── air_quality_analysis.ipynb
│
├── images/
│   ├── aqi_distribution.png
│   ├── air_quality_categories.png
│   ├── most_polluted_cities.png
│   ├── cleanest_cities.png
│   ├── highest_aqi_states.png
│   ├── most_frequent_pollutants.png
│   └── monthly_aqi_trend.png
│
├── requirements.txt
├── .gitignore
└── README.md
```

---

# 🚀 Getting Started

1. Clone this repository.

```bash
git clone https://github.com/your-username/air-quality-analysis.git
```

2. Install the required libraries.

```bash
pip install -r requirements.txt
```

3. Open the Jupyter Notebook and run all cells.

---

# 📌 Future Improvements

- Develop machine learning models for AQI prediction.
- Build an interactive dashboard using Streamlit or Plotly.
- Integrate real-time AQI APIs.
- Explore time-series forecasting techniques.
- Study relationships between meteorological variables and AQI.

---

## 👩‍💻 Author

**Hansika Poddar**

Grade 12 Student | AI • Machine Learning • Data Science Enthusiast

Building projects in Artificial Intelligence, Data Science, NLP, and Embedded Systems.