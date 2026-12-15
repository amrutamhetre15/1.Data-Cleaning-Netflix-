Raw shape: (8807, 12)
Cleaned shape: (8790, 14)
Raw nulls:
 show_id            0
type               0
title              0
director        2634
cast             825
country          831
date_added        10
release_year       0
rating             4
duration           3
listed_in          0
description        0
dtype: int64
Raw duplicates: 0



Rows and columns before and after
Missing values per column before cleaning
Number of duplicates found
Number of rows dropped



# Task 1: Data Cleaning and Preprocessing

## Objective
Clean and prepare a raw dataset containing missing values, duplicates and
inconsistent formats.

## Dataset
Netflix Movies and TV Shows (Kaggle)
- Raw file: `netflix_titles.csv`
- Cleaned file: `netflix_cleaned.csv`

## Tools Used
- Python 3
- Pandas
- Google Colab / Jupyter Notebook
- GitHub

## Steps Performed
1. Loaded the dataset and inspected it using `head()`, `info()`, `isnull()` and `duplicated()`.
2. Standardized column names (lowercase, no spaces).
3. Checked for and removed duplicate rows.
4. Handled missing values.
5. Standardized text values (removed extra spaces, fixed capitalization).
6. Converted `date_added` to datetime and formatted it as dd-mm-yyyy.
7. Corrected data types.
8. Verified the final dataset and saved it as CSV.

## Summary of Changes
| Item | Before | After |
|------|--------|-------|
| Rows | 8807 | (your number) |
| Columns | 12 | (your number) |
| Missing values | (your total) | 0 |
| Duplicates | (your number) | 0 |

**Missing values**
- `director`, `cast`, `country`: filled with "Unknown" because dropping them would remove too much data.
- `date_added`, `rating`, `duration`: very few rows were affected, so they were dropped.
- Some rows had the duration typed in the `rating` column. I moved these values to the `duration` column.

**Text standardization**
- Removed leading and trailing spaces.
- Converted `type` to title case.
- Kept only the first listed country in the `country` column.

**Date and data types**
- `date_added` converted to datetime and saved as dd-mm-yyyy.
- `release_year` converted to integer.
- `duration` split into `duration_value` (number) and `duration_unit` (text).

## Screenshots
Before cleaning: `screenshots/before_cleaning.png`
After cleaning: `screenshots/after_cleaning.png`

## How to Run
1. Open `data_cleaning.ipynb` in Jupyter or Google Colab.
2. Upload `netflix_titles.csv`.
3. Run all cells.