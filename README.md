 Iris Dataset Analysis

## Overview
This Python program loads the Iris dataset using Scikit-learn and performs basic data analysis tasks such as displaying dataset information, statistical summary, and checking for missing values.

## Technologies Used
- Python
- Pandas
- Scikit-learn

## Required Libraries
Install the required libraries using:

```bash
pip install pandas scikit-learn
```

## Dataset Used
The program uses the built-in **Iris Dataset** from Scikit-learn.

The dataset contains measurements of iris flowers, including:
- Sepal length
- Sepal width
- Petal length
- Petal width

## Features

### 1. Load Dataset
- Loads the Iris dataset using `load_iris()`.

### 2. Convert to DataFrame
- Converts the dataset into a Pandas DataFrame.

### 3. Display First 5 Rows
- Shows the first five rows of the dataset using `head()`.

### 4. Dataset Shape
- Displays the number of rows and columns.

### 5. Column Names
- Prints all feature names in the dataset.

### 6. Statistical Summary
Displays important statistics using `describe()`:
- Count
- Mean
- Standard deviation
- Minimum value
- Maximum value
- Quartiles (25%, 50%, 75%)

### 7. Missing Values Check
- Checks whether any null/missing values exist in the dataset.

## Output Example
The program displays:

- First 5 rows of dataset
- Dataset shape
- Column names
- Statistical summary
- Missing values count

## How to Run
1. Install required libraries.
2. Save the code in a file (example: `iris_analysis.py`).
3. Run the script.

```bash
python iris_analysis.py
```

## Sample Analysis
The program helps in:
- Understanding dataset structure
- Exploring feature names
- Statistical analysis of numerical data
- Checking data quality (missing values)

## Conclusion
This project is useful for beginners to learn basic data analysis using Pandas and Scikit-learn with the Iris dataset.
