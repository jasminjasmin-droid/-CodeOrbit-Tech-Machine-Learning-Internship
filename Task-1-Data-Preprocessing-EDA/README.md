# Task 1 - Data Preprocessing and Exploratory Data Analysis (EDA)

## Project Overview
This project focuses on data preprocessing and exploratory data analysis using the Titanic dataset as part of the CodeOrbit Tech Machine Learning Internship.

The objective is to clean the dataset, explore patterns, identify relationships between variables, and visualize meaningful insights.

## Dataset
- **Dataset:** Titanic Dataset
- **Source:** DataScienceDojo GitHub Repository
- **Format:** CSV

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab

## Work Performed

### 1. Data Inspection
- Examined dataset structure and dimensions.
- Identified columns and data types.
- Checked missing values and duplicate records.

### 2. Data Preprocessing
- Handled missing Age values using the median.
- Filled missing Embarked values using the mode.
- Dropped the Cabin column due to extensive missing values.
- Removed duplicate records.

### 3. Exploratory Data Analysis
- Generated descriptive statistics.
- Analyzed passenger survival rates.
- Explored survival based on gender and passenger class.
- Investigated age groups and fare distribution.
- Used histograms and boxplots for visualization.
- Applied the IQR method to identify potential outliers.
- Created a correlation heatmap.

## Key Observations
- Female passengers had a higher survival rate than male passengers.
- First-class passengers had better survival outcomes than passengers in lower classes.
- Fare showed a positive correlation with survival.
- Passenger class showed a negative correlation with survival.

## Project Files
| File | Description |
|---|---|
| `CodeOrbit_Task1_EDA.ipynb` | Complete notebook containing preprocessing, analysis, and visualizations |
| `titanic_cleaned.csv` | Cleaned dataset |

## Conclusion
This project demonstrates the importance of data preprocessing and exploratory data analysis in understanding datasets and identifying meaningful patterns before building machine learning models.

---
**Internship:** Machine Learning Internship  
**Organization:** CodeOrbit Tech
