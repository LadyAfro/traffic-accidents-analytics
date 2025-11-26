#  Traffic Accidents Analytics  
**Exploratory Data Analysis on US Traffic Accidents Dataset**

## Overview
This project analyzes traffic accident data from across the United States, focusing on:
- Temporal accident patterns  
- Weather conditions  
- Accident severity  
- Geographic distributions  
- Distance and visibility analysis  

The goal is to extract meaningful insights that help understand when, where, and why accidents occur.


## Project Structure
```
traffic-accidents-analytics/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── notebooks/
│   ├── 01_data_overview.ipynb
│   ├── 02_data_cleaning.ipynb
│   └── 03_eda.ipynb
│
└── reports/
    ├── Traffic_Accidents_Analytics.docx
    └── Traffic_Accidents_Analytics.pdf
```

## 🔎 1. Data Overview
The first notebook explores:
- Dataset dimensions  
- Column types  
- Missing values  
- General statistics  

The dataset initially contains **millions of rows**, which are sampled to 100k for performance.

---

##  2. Data Cleaning
Performed in `02_data_cleaning.ipynb`, including:

### ✔ Missing Values Handling
- Numeric columns → filled with median  
- Categorical columns → filled with mode  
- Columns with excessive missing values → removed  
- Datetime fields → converted to proper format

### ✔ Redundant Columns Dropped
Examples:
- `End_Lat`, `End_Lng`, `Wind_Chill(F)`, `Precipitation(in)`, etc.

### ✔ Output
A final processed dataset stored at:

data/processed/cleaned_100k.csv
---

## 📊 3. Exploratory Data Analysis (EDA)

### **3.1 Accidents per Hour**
Accidents peak:
- **07:00–08:00** (morning rush hour)  
- **16:00–17:00** (evening rush hour)

### **3.2 Accidents per Day of Week**
- Highest: **Friday**
- Lowest: **Sunday**

### **3.3 Severity Distribution**
Most accidents are **Severity 2** (minor).  
Severity 4 (critical accidents) is rare.

### **3.4 Weather Conditions**
Most accidents occur during:
- **Fair / Clear / Cloudy** weather  
(because more people drive in good conditions)

Rain, fog, and snow appear less frequently but tend to produce more severe events.

### **3.5 Correlation Heatmap**
No strong correlations with Severity.  
Weather-related features show moderate relationships with each other.

### **3.6 Day vs Night**
Most accidents occur **during the day** due to higher traffic volume.

### **3.7 State Analysis**
California (CA), Florida (FL), and Texas (TX) lead in total accidents.

### **3.8 City Analysis**
Major urban centers dominate accident counts.

### **3.9 Distance Distribution**
Most accidents involve **very short distances** (< 2 miles), indicating local roads & intersections.

---

##  Conclusions
- Traffic volume (time of day & day of week) strongly influences accident counts.  
- Most accidents occur in good weather due to increased road activity.  
- Severity is generally low, but harsh weather increases the risk of severe accidents.  
- Urban areas and high-population states dominate accident numbers.

---

##  Tools & Technologies
- Python  
- pandas  
- NumPy  
- Matplotlib  
- Seaborn  
- Jupyter Notebook  

---

## 📄 Final Report
The complete analysis is available in the `/reports` folder:

- **Traffic_Accidents_Analytics.docx**  
- **Traffic_Accidents_Analytics.pdf**

---


Data Analyst | Portfolio Project  
