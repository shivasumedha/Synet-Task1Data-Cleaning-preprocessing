# Titanic Dataset Data Cleaning Project

## Project Overview

This project performs data cleaning and preprocessing on the Titanic dataset using Python and Pandas.

The notebook includes:

* Loading the Titanic dataset
* Checking dataset information
* Handling missing values
* Removing duplicate records
* Encoding categorical values
* Renaming columns
* Dropping unnecessary columns
* Saving the cleaned dataset

---

## Files Included

* `Titanic-Dataset.csv` → Original dataset
* `task1.ipynb` → Jupyter Notebook containing data cleaning steps
* `cleaned_titanic.csv` → Final cleaned dataset

---

## Technologies Used

* Python
* Pandas
* Jupyter Notebook

---

## Steps Performed

### 1. Import Required Library

```python
import pandas as pd
```

### 2. Load Dataset

```python
data = pd.read_csv('Titanic-Dataset.csv')
```

### 3. Display Dataset Information

```python
data.info()
```

### 4. Check Missing Values

```python
data.isnull().sum()
```

### 5. Handle Missing Values

Missing values in the `Age` column were replaced using the median value.

```python
data['Age'] = data['Age'].fillna(data['Age'].median())
```

### 6. Remove Duplicate Rows

```python
data.drop_duplicates(inplace=True)
```

### 7. Encode Categorical Data

The `Sex` column was converted into numerical values.

```python
data['Sex'] = data['Sex'].map({'male': 0, 'female': 1})
```

### 8. Rename Columns

```python
data.rename(columns={
    'Pclass': 'PassengerClass',
    'SibSp': 'SiblingsSpouses',
    'Parch': 'ParentsChildren'
}, inplace=True)
```

### 9. Drop Unnecessary Columns

```python
data.drop(columns=['Name', 'Ticket'], inplace=True)
```

### 10. Save Cleaned Dataset

```python
data.to_csv('cleaned_titanic.csv', index=False)
```

---

## Output

The final cleaned dataset is saved as:

```bash
cleaned_titanic.csv
```

---

## How to Run the Project

1. Install Python
2. Install Pandas using:

```bash
pip install pandas
```

3. Open the notebook:

```bash
jupyter notebook task1.ipynb
```

4. Run all cells in sequence.

---

## Project Objective

The main objective of this project is to prepare raw data for analysis by cleaning and preprocessing the Titanic dataset.

---

## Author

Prepared for data preprocessing and data cleaning practice using the Titanic dataset.
