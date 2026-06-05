# PRODIGY_DS_02_Titanic_EDA

## Project Overview

This project was completed as part of the Data Science Internship at Prodigy InfoTech.

The objective of this task was to perform data cleaning and exploratory data analysis (EDA) on the Titanic dataset from Kaggle. The analysis focuses on understanding passenger characteristics, exploring relationships between variables, and identifying patterns associated with survival during the Titanic disaster.

## Dataset

The dataset used in this project is the Titanic dataset, which contains information about passengers aboard the RMS Titanic.

Key features include:

* Passenger ID
* Passenger Class
* Name
* Sex
* Age
* Number of Siblings/Spouses Aboard
* Number of Parents/Children Aboard
* Ticket Number
* Fare
* Embarkation Port
* Survival Status

## Project Structure

```text
PRODIGY_DS_02_Titanic_EDA/
│
├── data/
│   ├── train.csv
│   └── titanic_clean.csv
│
├── notebooks/
│   ├── 01_data_cleaning.ipynb
│   └── 02_eda.ipynb
│
├── requirements.txt
├── README.md
└── .gitignore
```

## Data Cleaning

The data cleaning process included:

* Inspecting dataset structure and data types
* Identifying missing values
* Visualizing missing data using Missingno
* Removing the `Cabin` column due to excessive missing values
* Replacing missing values in `Age` using the median
* Replacing missing values in `Embarked` using the mode
* Checking for duplicate records
* Standardizing column names
* Exporting a cleaned dataset for analysis

## Exploratory Data Analysis

The exploratory analysis was divided into three main sections:

### Univariate Analysis

The following variables were analyzed individually:

* Survival Status
* Gender
* Passenger Class
* Embarkation Port
* Age
* Fare

### Bivariate Analysis

Relationships between variables were explored, including:

* Survival by Gender
* Survival by Passenger Class
* Survival by Age
* Survival by Fare
* Survival by Embarkation Port

### Multivariate Analysis

Additional analysis was performed to understand combined effects:

* Survival by Gender and Passenger Class
* Correlation Matrix of Numerical Features

## Key Findings

The analysis revealed several important insights:

* The overall survival rate was approximately 38.38%.
* Male passengers represented the majority of travelers.
* Third-class passengers formed the largest passenger group.
* Most passengers embarked from Southampton.
* Female passengers had significantly higher survival rates than males.
* First-class passengers were more likely to survive than third-class passengers.
* Higher ticket fares were generally associated with better survival outcomes.
* Gender and passenger class were the strongest factors associated with survival.

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Missingno

## Installation

Clone the repository:

```bash
git clone https://github.com/your-username/PRODIGY_DS_02_Titanic_EDA.git
```

Navigate to the project directory:

```bash
cd PRODIGY_DS_02_Titanic_EDA
```

Install dependencies:

```bash
pip install -r requirements.txt
```

## Conclusion

This project demonstrates the complete workflow of a data analysis task, from data cleaning to exploratory analysis. The findings highlight how factors such as gender, passenger class, and ticket fare influenced survival outcomes aboard the Titanic.

## Author

Souleymane Konate

Data Science Intern – Prodigy InfoTech
