## 🏠 Beijing Housing Data Analysis Project

This project focuses on analyzing **real-world housing transaction data from Beijing**.  
The goal is to perform a comprehensive **Exploratory Data Analysis (EDA)** and uncover meaningful insights about housing prices, spatial distribution, and temporal trends using statistical methods and visualizations.

---

## 📂 Dataset Description

- **Source**: Real housing transaction records from Beijing
- **Data Type**: Tabular (CSV)
- **Encoding**: GBK
- **Key Features**:
  - `totalPrice`: Total transaction price
  - `square`: House area (m²)
  - `Lng`, `Lat`: Geographic coordinates
  - `district`: Administrative district
  - `floor`, `constructionTime`
  - `elevator`, `subway`
  - `tradeTime`: Transaction timestamp

The dataset represents **actual housing market behavior** and enables both spatial and temporal analysis.

---

## 🧩 Project Structure & Methodology

The project is structured into **five main stages**:

---

## 1️⃣ Data Loading & Cleaning
- Load raw housing data
- Remove unnecessary and redundant columns
- Identify missing values
- Handle missing data using:
  - Statistical imputation (mode for numerical features)
  - Row removal for critical missing categorical values

This step ensures data quality and prepares the dataset for reliable analysis.

---

## 2️⃣ Data Formatting & Outlier Removal
- Convert categorical codes into meaningful labels
- Transform columns such as:
  - Construction year
  - Floor level
- Detect and remove extreme price values using the **Interquartile Range (IQR)** method

This reduces noise and improves the robustness of downstream analysis.

---

## 3️⃣ Feature Engineering
Several new features are created to enhance analytical power:

- **Price per square meter**
- **Distance to Beijing city center**
  - Computed using latitude & longitude and spherical distance formulas

These engineered features are essential for spatial, statistical, and time-based insights.

---

## 4️⃣ Spatial Analysis & Visualization
Geospatial techniques are used to analyze housing distribution across Beijing.

Visualizations include:
- Scatter plots of house locations
- Price heatmaps
- Map overlays on Beijing’s geographical layout
- Visual comparison of districts, sizes, and distances

These plots provide an intuitive understanding of regional housing patterns.

---

## 5️⃣ Temporal Analysis of Housing Transactions
Transaction timestamps are converted to datetime format to enable **time-series analysis**.

Key analyses:
- Monthly trend of **average price per square meter**
- Quarterly frequency of house trades near the city center
- Long-term price evolution since 2010

This stage reveals how market behavior changes over time.

---

## 📈 Visualizations & Charts

The project includes a variety of plots, such as:
- Box plots for outlier detection
- Histograms of engineered features
- Regression plots (distance vs price)
- KDE plots comparing properties with/without elevators
- Time-series line charts
- Geographical scatter plots with color mapping

All visualizations are designed to be **clear, interpretable, and insightful**.

---

## 📊 Key Insights & Findings

- Housing prices generally **decrease with increasing distance** from the city center
- Properties with **elevators and subway access** tend to have higher prices
- Certain districts consistently show:
  - Higher price per square meter
  - Newer buildings
- Time-series analysis shows **clear long-term trends** in prices and transaction volume

---

## 🛠️ Tools & Technologies

- **Programming Language**: Python
- **Data Processing**: Pandas, NumPy
- **Visualization**: Matplotlib, Seaborn
- **Geospatial Analysis**: Coordinate-based distance calculations
- **Time-Series Analysis**: Pandas datetime & resampling

---

## 🎯 Conclusion

This project demonstrates a full **end-to-end data analysis pipeline**, starting from raw data preprocessing and ending with advanced spatial and temporal insights.

It serves as a strong example of applying data science techniques to a real-world dataset and is suitable for:
- Academic projects
- Data analysis portfolios
- Exploratory market studies
