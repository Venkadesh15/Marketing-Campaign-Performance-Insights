<div align="center">

# 📊 Marketing Campaign Performance Insights

**A Python analysis of marketing campaign effectiveness covering ROI, conversion rates, customer segments, channels, time trends and locations.**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=flat-square&logo=plotly&logoColor=white)
![Seaborn](https://img.shields.io/badge/Seaborn-4C8CBF?style=flat-square)
![VS Code](https://img.shields.io/badge/VS_Code-007ACC?style=flat-square&logo=visualstudiocode&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)

</div>

---

## 📑 Table of Contents

- [Project Overview](#-project-overview)
- [Key Metrics and Findings](#-key-metrics-and-findings)
- [Python Charts](#-python-charts)
- [Languages and Tools](#-languages-and-tools)
- [Workflow](#-workflow)
- [Data Cleaning and Preparation](#-data-cleaning-and-preparation)
- [Limitations and Future Improvements](#-limitations-and-future-improvements)
- [Data Source](#-data-source)
- [Installation and Setup](#-installation-and-setup)
- [Project Structure](#-project-structure)
- [Requirements](#-requirements)

---

## 📌 Project Overview

This project analyzes marketing campaign performance using Python and its data analysis and visualization libraries. It explores campaign effectiveness, Return on Investment (ROI), conversion rates, customer segmentation, channel performance, engagement scores, time-based trends and geographical insights.

### 🎯 Objectives

- Analyze marketing campaign performance and effectiveness.
- Evaluate ROI, acquisition cost and conversion rates.
- Understand customer segments and target audience distribution.
- Compare marketing channel effectiveness.
- Identify campaign engagement trends over time.
- Analyze geographical campaign performance.
- Generate business insights through data visualization.

### ❓ Business Questions

| # | Area | Question |
|---|------|----------|
| 1 | Campaign performance | How do acquisition cost, conversion rate and engagement relate to ROI? |
| 2 | ROI | Which campaign type and which company have the highest average ROI? |
| 3 | Customer segments | Which customer segment converts best, overall and within each language? |
| 4 | Channels | Which channel has the highest average conversion rate, and how is total ROI split across channels? |
| 5 | Time trends | How do campaign duration, conversion rate and engagement score change over time? |
| 6 | Locations | Which location has the highest average acquisition cost, and how does ROI split by location? |

---

## 📊 Key Metrics and Findings

The script produces a summary report with the metrics below.

| Metric | What it measures |
|--------|------------------|
| Total campaigns | Number of campaign records |
| Unique campaigns | Number of distinct campaign IDs |
| Average conversion rate | Mean conversion rate across campaigns |
| Average acquisition cost | Mean cost to acquire a customer |
| Average ROI | Mean return on investment |
| Average engagement score | Mean engagement score |
| Top campaign type | Campaign type with the highest average ROI |
| Top company | Company with the highest average ROI |
| Top channel | Channel with the highest average conversion rate |
| Costliest location | Location with the highest average acquisition cost |
| Top customer segment | Segment with the highest average conversion rate |

<!-- PLACEHOLDER: add the actual values from the script's summary report output as a "Result" column -->

> [!NOTE]
> The project notes list these summary metrics but do not include their values, so no figures are shown here. Run the script to generate them.

---

## 📈 Python Charts

The workflow lists **18 visualizations**:

| Theme | Charts |
|-------|--------|
| 📍 Campaign performance (5) | Scatter: acquisition cost vs ROI · Bar: average conversion rate by channel · Box: engagement score by campaign type · Bar: average ROI by company · Heatmap: engagement score and conversion rate correlation |
| 👥 Customer segmentation (4) | Count plot: target audience distribution · Bar: conversion rate by segment and language · Box: acquisition cost by segment and channel · Bar: average conversion rate by language |
| 📡 Channel effectiveness (3) | Bar: engagement score by channel and campaign type · Pie: total ROI by channel · Scatter: clicks vs impressions by channel |
| ⏱️ Time-based (3) | Histogram: campaign duration · Line: conversion rate over time by company · Line: engagement score trend over time |
| 🌍 Geographical (3) | Bar: average acquisition cost by location · Bar: conversion rate by location and target audience · Pie: total ROI by location |

<!-- PLACEHOLDER: add chart screenshots here, e.g. ![Chart name](path/to/image.png) -->

---

## 🛠️ Languages and Tools

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge&logo=plotly&logoColor=white)
![Seaborn](https://img.shields.io/badge/Seaborn-4C8CBF?style=for-the-badge)
![VS Code](https://img.shields.io/badge/VS_Code-007ACC?style=for-the-badge&logo=visualstudiocode&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)

| Technology | Purpose |
|------------|---------|
| 🐍 Python | Programming language |
| 🔢 NumPy | Numerical operations |
| 🐼 Pandas | Data manipulation and analysis |
| 📊 Matplotlib | Data visualization |
| 🎨 Seaborn | Statistical data visualization |
| 💻 VS Code | Development environment |

---

## 🔄 Workflow

1. **Import libraries:** NumPy, Pandas, Matplotlib and Seaborn, then configure the visualization theme.
2. **Load the dataset:** read the CSV with Pandas, display the first five records and verify the load.
3. **Explore the data:** dimensions, column names, data types, dataset info and descriptive statistics.
4. **Analyze categories:** unique campaign IDs, locations and customer segments, plus campaign type and channel frequencies.
5. **Prepare and clean:** see [Data Cleaning and Preparation](#-data-cleaning-and-preparation).
6. **Analyze campaign performance:** ROI, acquisition cost, conversion rate and engagement visuals.
7. **Analyze customer segments:** audience distribution and conversion by segment and language.
8. **Analyze channels:** engagement, ROI share and clicks vs impressions.
9. **Analyze time-based trends:** duration, conversion rate and engagement over time.
10. **Analyze geography:** acquisition cost, conversion rate and ROI share by location.
11. **Summarize key findings:** generate the summary report described in [Key Metrics and Findings](#-key-metrics-and-findings).

---

## 🧼 Data Cleaning and Preparation

| Step | Operation |
|------|-----------|
| 1 | Create a copy of the original dataset |
| 2 | Convert `Date` to datetime format |
| 3 | Extract numerical values from `Duration` |
| 4 | Convert numerical columns to appropriate data types |
| 5 | Remove rows with missing dates |
| 6 | Fill missing numerical values with the **median** |
| 7 | Fill missing categorical values with the **mode** |

> [!NOTE]
> The project notes do not describe any engineered features. The `Duration` extraction and `Date` conversion are type transformations of existing columns. Row counts before and after cleaning are not given in the notes.

<!-- PLACEHOLDER: add before/after row and column counts if you want a before/after table -->

---

## 🚧 Limitations and Future Improvements

### Limitations

- The notes describe no forecasting or predictive model, and **none is claimed here**.
- The analysis is descriptive and visual, built on a single CSV file.
- The dataset size and time period are not stated in the project notes.

<!-- PLACEHOLDER: add future improvements if you plan any -->

---

## 📚 Data Source

**Dataset:** Marketing Campaign Dataset  
**Source:** GitHub – ArchanaInsights  
🔗 [Download / View Dataset](https://raw.githubusercontent.com/ArchanaInsights/Datasets/main/marketing_campaign.csv)

**Fields:** Campaign ID, Company, Campaign Type, Target Audience, Duration, Channel Used, Conversion Rate, Acquisition Cost, ROI, Location, Language, Customer Segment, Engagement Score, Clicks, Impressions, Date.

<!-- PLACEHOLDER: add dataset size (rows and columns) and the date range covered -->

---

## ⚙️ Installation and Setup

**1. Clone the repository**

```bash
git clone https://github.com/your-username/Marketing-Campaign-Performance-Insights.git
```

<!-- PLACEHOLDER: replace your-username with your actual GitHub username -->

**2. Open the project folder**

```bash
cd Marketing-Campaign-Performance-Insights
```

**3. Install the required libraries**

```bash
py -m pip install numpy pandas matplotlib seaborn
```

Or install from the requirements file:

```bash
py -m pip install -r requirements.txt
```

**4. Run the Python file**

```bash
py "Marketing Campaign Performance Insights.py"
```

---

## 📁 Project Structure

```text
Marketing-Campaign-Performance-Insights/
│
├── Marketing Campaign Performance Insights.py
├── README.md
└── requirements.txt
```

---

## 📦 Requirements

`requirements.txt`:

```text
numpy
pandas
matplotlib
seaborn
```
