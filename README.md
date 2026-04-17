# Aim: Create Dataset and Load Dataset

# Theory: 
Pandas is a powerful Python library used for handling and analyzing structured data. It provides efficient tools for creating, storing, loading, and analyzing datasets.

In this experiment, both dataset creation and dataset loading from external files are performed, along with multiple operations to understand and analyze the data.

Dataset Creation:

A dataset can be created using a dictionary in Python and then converted into a DataFrame.

Saving Dataset:

The created dataset can be saved into a CSV file using df.to_csv("student_data.csv", index=False)

Basic DataFrame Operations:
1. df.shape - Shape of Dataset
2. df.size - Size of Dataset
3. df.info() - Information of Dataset
4. df.describe() - Descriptive Statistics
5. df.head() - Displays first 5 rows
6. df.tail() - Displays last 5 rows
7. df.columns - Column Names
8. df.sample(5) - Displays 5 random rows from dataset
9. df.info() - Provides detailed structure of dataset including null values
10. df.dtypes - Displays datatype of each column
11. df.isnull().sum() - Shows number of missing (null) values in each column
12. df.duplicated().sum() - Returns number of duplicate rows
13. df.nunique() - Returns number of unique values in each column
