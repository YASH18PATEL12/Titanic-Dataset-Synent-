# Titanic Dataset - Data Cleaning & Preprocessing

## Objective
The objective of this project was to clean and prepare the Titanic dataset for further analysis by handling missing values, removing duplicate records, converting data types, and renaming columns.

## Tools Used
- Python
- Pandas
- Jupyter Notebook / VS Code

## Tasks Performed

### 1. Data Loading
- Imported the Titanic dataset using Pandas.
- Examined the dataset structure using:
  - `head()`
  - `info()`
  - `describe()`

### 2. Handling Missing Values
- Identified missing values using:
  ```python
  df.isnull().sum()
  ```
- Filled missing values in the Age column using the mean value.
- Filled missing values in the Embarked column using the mode value.
- Removed the Cabin column due to a large number of missing entries.

### 3. Removing Duplicates
- Checked duplicate records using:
  ```python
  df.duplicated().sum()
  ```
- Removed duplicate rows using:
  ```python
  df.drop_duplicates()
  ```

### 4. Data Type Conversion
- Checked data types using:
  ```python
  df.dtypes
  ```
- Converted categorical columns such as Sex and Embarked into category data type.

### 5. Renaming Columns
- Renamed selected columns to improve readability and consistency.

### 6. Saving Cleaned Dataset
- Exported the cleaned dataset as:
  ```
  cleaned_titanic.csv
  ```

## Outcome
A clean and structured dataset was produced, ready for exploratory data analysis and machine learning tasks.