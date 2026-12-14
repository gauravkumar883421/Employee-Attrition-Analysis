# Employee Attrition Analysis | Exploratory Data Analysis (EDA)

## Project Overview

Employee attrition is an important challenge for organizations because employee turnover can affect productivity, recruitment costs, and business performance.

This project performs Exploratory Data Analysis (EDA) on an HR Analytics dataset using Python to understand employee characteristics and identify patterns associated with employee attrition.

The analysis focuses on employee demographics, job satisfaction, monthly income, department, job roles, work experience, and other workplace factors.

## Project Objectives

- Understand employee data through exploratory analysis.
- Perform data cleaning and preprocessing.
- Identify and handle missing values.
- Detect and remove duplicate records.
- Analyze numerical and categorical variables.
- Explore relationships between employee attributes and attrition.
- Create meaningful visualizations to communicate findings.
- Identify potential factors associated with employee turnover.

## Dataset Information

- **Dataset:** HR Analytics Dataset
- **Total Records:** 1,480 (as reported during initial inspection)
- **Target Variable:** Attrition
- **Data Type:** Numerical and Categorical

The dataset contains employee information such as age, gender, department, job role, monthly income, job satisfaction, years at company, overtime, and attrition status.

## Technologies & Libraries Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Jupyter Notebook | Interactive analysis |

## Project Workflow

### 1. Data Loading and Inspection
- Imported the dataset using Pandas.
- Examined dataset structure and dimensions.
- Inspected column names and data types.
- Generated descriptive statistics.

### 2. Data Cleaning
- Checked for missing values.
- Identified duplicate records.
- Handled missing values.
- Removed unnecessary columns.
- Reset the DataFrame index.

### 3. Exploratory Data Analysis

**Univariate Analysis**
- Age distribution
- Monthly income distribution
- Employee attrition distribution
- Gender distribution
- Job role distribution

**Bivariate Analysis**
- Age vs Attrition
- Monthly Income vs Attrition
- Department vs Attrition
- Job Satisfaction vs Attrition
- Years at Company vs Attrition

**Multivariate Analysis**
- Correlation analysis between numerical variables.
- Relationships among employee attributes and attrition.

### 4. Data Visualization

Used Matplotlib and Seaborn to create visualizations and identify patterns in employee data.

## Key Areas of Investigation

- Employee attrition distribution.
- Department-wise attrition patterns.
- Relationship between monthly income and attrition.
- Impact of overtime on employee attrition patterns.
- Employee tenure and turnover trends.
- Job satisfaction and attrition patterns.
- Age and job role distribution.

## Business Value

The analysis can help organizations explore employee turnover patterns and identify areas that may require further investigation.

Potential applications include:

- Understanding employee retention challenges.
- Identifying departments with higher attrition.
- Exploring compensation-related patterns.
- Evaluating the relationship between job satisfaction and employee turnover.
- Supporting data-driven HR decisions.

## Project Structure

```text
Employee-Attrition-Analysis/
│
├── data/
│   └── HR_Analytics.csv
│
├── notebooks/
│   └── Employee_Attrition_EDA.ipynb
│
├── images/
│
├── README.md
├── requirements.txt
└── .gitignore
```

## How to Run This Project

### Step 1: Clone the Repository

```bash
git clone https://github.com/gauravkumar883421/Employee-Attrition-Analysis.git
```

### Step 2: Navigate to the Project Directory

```bash
cd Employee-Attrition-Analysis
```

### Step 3: Install Required Libraries

```bash
pip install -r requirements.txt
```

### Step 4: Open Jupyter Notebook

```bash
jupyter notebook
```

### Step 5: Run the Notebook

Open `notebooks/Employee_Attrition_EDA.ipynb` and execute the cells.

## Conclusion

This project demonstrates practical knowledge of Python-based data analysis, data cleaning, exploratory data analysis, statistical exploration, and data visualization.

It provides insights into employee attrition patterns and demonstrates how exploratory data analysis can support better understanding of HR-related business problems.

## Author

**Python Developer | Data Analysis Enthusiast**

