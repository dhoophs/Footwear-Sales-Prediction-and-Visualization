# 👟 Footwear Sales Prediction and Visualization

A time-series forecasting and data visualization project that analyzes historical footwear sales and predicts future sales trends across Middle Eastern countries using Python and Facebook Prophet.

## 📌 Project Overview

The goal of this project is to analyze footwear sales patterns, understand sales trends across different countries, and forecast future demand using time-series forecasting.

The project combines sales data with product, location, and time-related information to explore historical performance and generate country-level sales forecasts.

## 🎯 Objectives

- Analyze historical footwear sales data.
- Identify sales trends across different countries and time periods.
- Explore sales patterns based on brands, product categories, gender, seasons, and sales channels.
- Understand the relationship between regional events and sales trends.
- Predict future footwear sales using Facebook Prophet.
- Visualize historical sales, forecasts, trends, and seasonality.

## 🛠️ Tech Stack

- **Programming Language:** Python
- **Data Analysis:** Pandas, NumPy
- **Forecasting:** Facebook Prophet
- **Visualization:** Matplotlib
- **Environment:** Jupyter Notebook

## 📊 Project Workflow

### 1. Exploratory Data Analysis (EDA)

Performed exploratory analysis to understand the footwear sales dataset.

Areas explored include:
- Sales distribution across different channels.
- Brand and product category analysis.
- Sales distribution by gender.
- Seasonal product distribution.
- Store concepts and store formats.
- Weekly sales patterns.

### 2. Data Preprocessing

Combined multiple datasets to prepare the information required for forecasting.

Datasets include:
- Footwear sales data
- Item master data
- Location master data
- Time dimension data

Important fields used:
- `Time.[WeekKey]` – Time information.
- `Total Sales Units` – Number of units sold.
- `Location.[Location Country]` – Country associated with sales.

The sales data was grouped by country and date to calculate total sales units for forecasting.

### 3. Time-Series Forecasting

Used Facebook Prophet to model historical sales patterns and generate future sales predictions.

The forecasting process includes:
1. Preparing the time-series dataset.
2. Selecting the country for forecasting.
3. Training the Prophet model on historical sales.
4. Generating future dates.
5. Predicting future sales.
6. Visualizing forecast results.

The model generates:
- `yhat` – Predicted sales.
- `yhat_lower` – Lower forecast estimate.
- `yhat_upper` – Upper forecast estimate.

### 4. Country-Wise Forecasting

Generated individual sales forecasts for the following countries:

- United Arab Emirates
- Saudi Arabia
- Qatar
- Oman
- Kuwait
- Bahrain

### 5. Data Visualization

Used Matplotlib and Prophet's built-in visualization functions to represent:

- Historical sales trends.
- Predicted sales patterns.
- Forecast uncertainty intervals.
- Trend components.
- Seasonality components.
- Regional festivals and events alongside historical sales patterns.

## 📈 Results

The project produces country-level footwear sales forecasts and visualizations that help explore historical sales behavior and potential future trends.

Prophet's forecast intervals provide an estimated range around the predicted sales values, while its component plots help understand underlying trends and seasonal patterns.

## 📁 Repository Structure

```text
Footwear-Sales-Prediction-and-Visualization/
│
├── EDA .ipynb
├── final.ipynb
├── merged final.ipynb
├── festivals.docx
│
└── README.md
```

**Note:** The original repository does not currently contain all the CSV datasets referenced by the notebooks. The required datasets must be available locally before running the analysis.

## ⚙️ Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/dhoophs/Footwear-Sales-Prediction-and-Visualization.git
```

### 2. Navigate to the project directory

```bash
cd Footwear-Sales-Prediction-and-Visualization
```

### 3. Install dependencies

```bash
pip install pandas numpy matplotlib prophet jupyter
```

### 4. Add the required datasets

Place the required CSV files in the project directory, using the filenames referenced in the respective notebooks.

### 5. Run Jupyter Notebook

```bash
jupyter notebook
```

Open the notebooks to explore the data analysis and forecasting workflow.

## 📚 Key Learnings

- Practical experience with time-series forecasting.
- Data cleaning, preprocessing, and merging multiple datasets.
- Exploratory data analysis using Python.
- Working with Facebook Prophet.
- Understanding sales trends and seasonality.
- Creating meaningful data visualizations.

## 👨‍💻 Author

**H S Dhoop**

- GitHub: [@dhoophs](https://github.com/dhoophs)
- Email: hsdhoop143@gmail.com
