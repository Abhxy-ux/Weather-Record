# Weather-Record

### Course Details  
- **Department:** SOET  
- **Programme:** BTech 
- **Semester:** 3rd  
- **Course Code:** ENCS205 / ENCA201  
- **Course:** Data Structures  
- **Assignment:** 01  

---

## Overview  
The goal of this project is to build a simple system to store and manage weather data (temperature by date and city). The idea is to understand how arrays and abstract data types (ADTs) can be used for organizing real-world information.  

We’re mainly working with:  
- **A Weather Record ADT** (for storing date, city, and temperature).  
- **2D arrays** (rows = years, columns = cities).  
- **Row-major vs column-major access** (to see how memory traversal works).  
- **Sparse data handling** (missing values replaced with a sentinel like `-999`).  
- **Time & space complexity** (to analyze how efficient the operations are).  

---

## Features  

# 1. Weather Record ADT  
Each record keeps:  
- Date  
- City  
- Temperature  

Basic operations:  
- **Insert** a new record  
- **Delete** a record  
- **Retrieve** temperature for a city in a given year  

# 2. Memory Representation  
- Data stored in a 2D array (year × city).  
- Row-major: process one year at a time.  
- Column-major: process one city at a time.  

# 3. Sparse Data  
- If some data is missing, we fill it with a sentinel (`-999`) so the structure stays intact.  

# 4. Complexity  
- Insert → O(1)  
- Delete → O(1)  
- Retrieve → O(1)  
- Space → O(n × m), where n = number of years, m = number of cities  

---

## Example

```python
years = [2023, 2024, 2025]
cities = ["Delhi", "Mumbai", "Chennai"]

s
