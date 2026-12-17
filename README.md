# Titanic Exploratory Data Analysis (EDA)

## Project Overview
This project explores the Titanic passenger dataset to identify patterns and factors associated with passenger survival.

## Tools and Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Dataset
- Passenger records: 891
- Original columns: 12
- Columns after cleaning: 11
- Source: [Kaggle Titanic Dataset](https://www.kaggle.com/competitions/titanic/data)

## Data Cleaning
- Identified missing values and checked duplicate records.
- Filled 177 missing Age values using median imputation.
- Filled 2 missing Embarked values using mode imputation.
- Removed Cabin due to excessive missing values.
- Verified the cleaned dataset and exported it as a CSV file.

## Exploratory Data Analysis
- Overall passenger survival
- Gender-based survival
- Passenger class analysis
- Age distribution
- Ticket fare analysis
- Embarkation port analysis
- Correlation analysis

## Visualizations

### Passenger Survival
![Passenger Survival](output/survival.png)

### Gender-Based Survival
![Gender-Based Survival](output/gender_survival.png)

### Passenger Class Survival
![Passenger Class Survival](output/class_survival.png)

### Correlation Heatmap
![Correlation Heatmap](output/correlation_heatmap.png)

## Key Findings
- Overall survival rate was 38.38%.
- Female passengers had a survival rate of 74.20%, compared with 18.89% for male passengers.
- First-class passengers had the highest survival rate (62.96%), while third-class passengers had the lowest (24.24%).
- Surviving passengers generally had higher median ticket fares.
- Cherbourg had the highest survival rate among the boarding ports.

## Project Structure
```text
Day5_Titanic_EDA/
├── Dataset/
│   └── titanic_cleaned.csv
├── output/
│   ├── survival.png
│   ├── gender_survival.png
│   ├── class_survival.png
│   └── correlation_heatmap.png
├── Titanic_EDA.ipynb
└── README.md
```

## Conclusion
This project demonstrates practical skills in data cleaning, exploratory data analysis, statistical interpretation, data visualization and insight generation using Python. Observed relationships indicate associations rather than causation, and median imputation may affect the age distribution.
