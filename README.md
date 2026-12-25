# 🇮🇳 Unemployment Analysis with Python

## 📌 Project Overview

Unemployment Analysis with Python is a Data Analytics and Machine Learning project that explores unemployment trends across different states of India.

The project uses Python to analyze unemployment rates, compare rural and urban employment patterns, understand monthly trends, and investigate the impact of COVID-19 on unemployment.

It also uses a Random Forest Regression model to predict unemployment rates based on available employment-related features.

## 🎯 Project Objectives

- Analyze unemployment rates across Indian states.
- Compare unemployment rates between rural and urban areas.
- Identify monthly and seasonal unemployment patterns.
- Study the impact of COVID-19 on unemployment in India.
- Visualize unemployment trends using different charts.
- Build a Machine Learning model to predict unemployment rates.

## 🛠️ Technologies & Libraries Used

| Technology | Purpose |
|---|---|
| Python | Programming |
| Pandas | Data manipulation |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Scikit-learn | Machine Learning |
| Jupyter Notebook | Development environment |

## 📂 Dataset Information

This project uses two CSV datasets:

**1. Unemployment in India.csv**
- Region
- Date
- Frequency
- Estimated Unemployment Rate (%)
- Estimated Employed
- Estimated Labour Participation Rate (%)
- Area (Rural/Urban)

**2. Unemployment_Rate_upto_11_2020.csv**
- Region
- Date
- Frequency
- Estimated Unemployment Rate (%)
- Estimated Employed
- Estimated Labour Participation Rate (%)
- Region.1
- Longitude
- Latitude

## 🔍 Project Workflow

### 1. Data Collection
Loaded both unemployment datasets using Pandas.

### 2. Data Cleaning
- Removed duplicate records.
- Cleaned column names.
- Converted date columns into datetime format.
- Converted unemployment rates into numeric values.
- Removed rows with missing important values.

### 3. Exploratory Data Analysis (EDA)
- Analyzed dataset structure and information.
- Calculated average unemployment rates.
- Identified highest and lowest unemployment rates.
- Generated statistical summaries.

### 4. Data Visualization
Created different visualizations:

- Unemployment Rate Trends in India.
- State-wise Unemployment Rate Comparison.
- Rural vs Urban Unemployment.
- Impact of COVID-19 on Unemployment.
- Monthly Unemployment Patterns.

### 5. COVID-19 Impact Analysis
Compared unemployment rates before COVID-19 and during/after the lockdown period to understand changes in employment patterns.

### 6. Machine Learning – Random Forest Regression

Implemented a Random Forest Regression model.

**Input Features:**
- Region
- Area
- Estimated Employed
- Estimated Labour Participation Rate (%)
- Month

**Target Variable:**
- Estimated Unemployment Rate (%)

The dataset was divided into training and testing sets using an 80:20 split.

### 7. Model Evaluation

Evaluated the Machine Learning model using:

- Mean Absolute Error (MAE)
- R² Score
- Actual vs Predicted Unemployment Rate Visualization

## 📊 Key Analysis

The project explores:

- Differences in unemployment rates across Indian states.
- Rural and urban unemployment comparisons.
- Changes in unemployment during the COVID-19 period.
- Monthly unemployment patterns.
- Actual and predicted unemployment rates using Machine Learning.

## 🚀 How to Run the Project

**Step 1: Clone the repository**

```bash
git clone https://github.com/mayankahir1717/Unemployment-Analysis-with-Python.git
```

**Step 2: Navigate to the project folder**

```bash
cd Unemployment-Analysis-with-Python
```

**Step 3: Install required libraries**

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

**Step 4: Start Jupyter Notebook**

```bash
jupyter notebook
```

**Step 5:** Open `task2.ipynb` and run all cells.

Make sure both CSV datasets are in the same project folder.

## 📁 Project Structure

```text
Unemployment-Analysis-with-Python/
│
├── task2.ipynb
│
├── Unemployment in India.csv
│
├── Unemployment_Rate_upto_11_2020.csv
│
└── README.md
```

## 💡 Conclusion

This project demonstrates how Python, Data Analytics, and Machine Learning can be used to understand unemployment trends in India.

Through data cleaning, exploratory data analysis, data visualization, and Random Forest Regression, the project explores state-wise unemployment, rural and urban differences, monthly patterns, and the impact of COVID-19.

It also demonstrates how Machine Learning can help estimate unemployment rates using employment-related data.

## 👨‍💻 Author

**Mayank Ahir**

Data Analyst | Business Analyst

- **GitHub:** [mayankahir1717](https://github.com/mayankahir1717)
- **LinkedIn:** [Mayank Ahir](https://linkedin.com/in/mayank-ahir-4514a537b)

---

⭐ If you find this project useful, don't forget to star the repository!
