### Airbnb Listings EDA Project (New York) 

---

## Project Overview
This project performs full **Data Cleaning** on New York Airbnb data.

---

## 🛠️ Tools
Python · Pandas · Jupyter Notebook
 
---
## The steps covered are:
1. Load Data - Import the raw CSV in Jupyter Notebook 
2. Explore - Inspect columns, dtypes, and missing values
3. Drop Redundant Columns - Remove low-quality or irrelevant features
4. Rename Columns - Standardise to UPPER_CASE
5. Remove Duplicates - Detect and drop exact duplicate rows
6. Handle Missing Values - Drop high-NaN columns and remaining NaN rows
7. Clean Individual Columns - Fix encoding issues and convert types
8. Export - Save the cleaned dataset as a CSV

---

## Objective
The goal of this project is to improve our data cleaning skills.

---

## Dataset
[Airbnb Open Data (Kaggle)](https://www.kaggle.com/datasets/arianazmoudeh/airbnbopendata)
The dataset contains **102599  rows** and **26 column**, including:
- **id**: Unique identifier for each listing  
- **name**: Title of the Airbnb listing  
- **host_name**: Name of the host  
- **neighborhood_group**: Group (borough) where the listing is located  
- **latitude/longitude**: Geolocation of listings  
- **price**: Nightly rental price  
- **room_type**: Type of accommodation (e.g., shared home, private room, hotel room)  
- **reviews_per_month**: Average monthly reviews for the listing  
- **availability_365**: Number of available days in the year  

---

## Steps and Workflow

### 1. Data Cleaning
Kept only 18 useful columns
- Create a working copy of the dataframe 
- **Handle missing data**:'reviews per month', 'review rate number', 'calculated host listings count', 'availability 365', 'house_rules', 'license' had null_values.
- Removed **541 duplicate** rows
- Handled missing values via individual columns (NaN_values) 
- Convert boolean True/False values in `instant_bookable` to 1/0 integers
- Clean **PRICE and SERVICE_FEE** (Both columns has strings with currency symbols (eg.$) and change dtype from string(object) to int.
- **Reset the index** after dropping duplicates and NaN rows
- Found 12 listings with **negative minimum nights**, which is not possible

---

## 🙏 Credit
Learned from: [Data Cleaning with Python Pandas: Hands-On Tutorial with Real World Data](https://www.youtube.com/watch?v=I7DZP4rVQOU&list=PLTsu3dft3CWhOUPyXdLw8DGy_1l2oK1yy)
