# Experiment 4: Aggregate Functions, Group By and Having Clause

## AIM
To study and implement aggregate functions, GROUP BY, and HAVING clause with suitable examples.

## THEORY

### Aggregate Functions
These perform calculations on a set of values and return a single value.

- **MIN()** – Smallest value  
- **MAX()** – Largest value  
- **COUNT()** – Number of rows  
- **SUM()** – Total of values  
- **AVG()** – Average of values

**Syntax:**
```sql
SELECT AGG_FUNC(column_name) FROM table_name WHERE condition;
```
### GROUP BY
Groups records with the same values in specified columns.
**Syntax:**
```sql
SELECT column_name, AGG_FUNC(column_name)
FROM table_name
GROUP BY column_name;
```
### HAVING
Filters the grouped records based on aggregate conditions.
**Syntax:**
```sql
SELECT column_name, AGG_FUNC(column_name)
FROM table_name
GROUP BY column_name
HAVING condition;
```

**Question 1**
--
How many patients are covered by each insurance company?

Sample table:Insurance Table

name               type
-----------------  ----------
InsuranceID        INTEGER
PatientID          INTEGER
InsuranceCompany   TEXT
PolicyNumber       TEXT
PolicyHolder       TEXT
ValidityPeriod     TEXT

```sql
SELECT InsuranceCompany, COUNT(DISTINCT PatientID) AS TotalPatients
FROM Insurance
GROUP BY InsuranceCompany
ORDER BY InsuranceCompany;

```

**Output:**
<img width="1189" height="825" alt="AdobeExpressPhotos_b8fcbe661e1e4390acd6a4e368ab199f_CopyEdited" src="https://github.com/user-attachments/assets/446299bd-a4d9-45f0-8f74-6ab908e5d32e" />


**Question 2**
---
How many patients are there in each age group category (e.g., under 20, 20-30, 30-40, etc.)?

Sample table: Patients Table
<img width="1076" height="161" alt="image" src="https://github.com/user-attachments/assets/85daf159-8b9a-4ca9-8a53-ae8b3d7723b0" />




For example:

Result
AgeGroup    TotalPatients
----------  -------------
20-30       1
31-40       5
41-50       3
Above 50    1


```sql
SELECT
CASE
WHEN (strftime('%Y', '2024-06-01') - strftime('%Y', DateOfBirth)) - (strftime('%m-%d', '2024-06-01') < strftime('%m-%d', DateOfBirth)) < 20
THEN 'Under 20'
WHEN (strftime('%Y', '2024-06-01') - strftime('%Y', DateOfBirth)) - (strftime('%m-%d', '2024-06-01') < strftime('%m-%d', DateOfBirth)) BETWEEN 20 AND 30
THEN '20-30'
WHEN (strftime('%Y', '2024-06-01') - strftime('%Y', DateOfBirth)) - (strftime('%m-%d', '2024-06-01') < strftime('%m-%d', DateOfBirth)) BETWEEN 31 AND 40
THEN '31-40'
WHEN (strftime('%Y', '2024-06-01') - strftime('%Y', DateOfBirth)) - (strftime('%m-%d', '2024-06-01') < strftime('%m-%d', DateOfBirth)) BETWEEN 41 AND 50 
THEN '41-50'
ELSE 'Above 50'
END AS AgeGroup,
COUNT(*) AS TotalPatients
FROM Patients
GROUP BY AgeGroup;

```

**Output:**

<img width="1185" height="592" alt="AdobeExpressPhotos_8b70eb0bcedd43c389683d24227346a4_CopyEdited" src="https://github.com/user-attachments/assets/f7940f25-354d-4649-8fff-f4e15b7c1d4b" />


**Question 3**
---
How many male and female doctors are there in each medical specialty?

Sample table:Doctors Table
<img width="1039" height="162" alt="image (4)" src="https://github.com/user-attachments/assets/77f5d0ec-25ce-4933-99c2-a71661ba73a8" />




For example:

Result
Specialty          Gender    TotalDoctors
-----------------  --------  --------------
Cardiology         Male      1
Dermatology        Male      1
Gastroenterology   Female    4
Gastroenterology   Male      1
Pediatrics         Female    1
Pediatrics         Male      2


```sql
SELECT 
Specialty,
Gender,
COUNT(*) AS TotalDoctors
FROM Doctors
GROUP BY Specialty, Gender;
```

**Output:**

<img width="1194" height="791" alt="AdobeExpressPhotos_86c57117240f4e919c8ee9eef57a4b75_CopyEdited" src="https://github.com/user-attachments/assets/bb663050-9e18-44b3-93db-0e74090dbfb9" />


**Question 4**
---
Write a SQL query to find how many employees have an income greater than 50K?

Table: employee

name        type
----------  ----------
id          INTEGER
name        TEXT
age         INTEGER
city        TEXT
income      INTEGER
For example:

Result
employees_count
---------------
8


```sql
SELECT COUNT(*) AS employees_count
FROM employee
WHERE income > 50000;

```

**Output:**

<img width="1182" height="434" alt="AdobeExpressPhotos_287aed020edd4353a1e2334d1f535a46_CopyEdited" src="https://github.com/user-attachments/assets/f07422e6-8875-48c4-806a-0b8210cc0f76" />


**Question 5**
---
Write a SQL query to find the total amount of fruits with a unit type of 'LB'.

Note: Inventory attribute contains amount of fruits

Table: fruits

name        type
----------  ----------
id          INTEGER
name        TEXT
unit        TEXT
inventory   INTEGER
price       REAL
 

For example:

Result
total
----------
225


```sql
SELECT SUM(inventory) AS total
FROM fruits
WHERE unit = 'LB';
```

**Output:**
<img width="841" height="437" alt="AdobeExpressPhotos_28301820769740fe98b3d7fc4ee92299_CopyEdited" src="https://github.com/user-attachments/assets/685b2f87-9c64-4c05-81a8-08fed4b6beb0" />


**Question 6**
---
Write a SQL query to find the maximum purchase amount.

Sample table: orders

ord_no      purch_amt   ord_date    customer_id  salesman_id

----------  ----------  ----------  -----------  -----------

70001       150.5       2012-10-05  3005         5002

70009       270.65      2012-09-10  3001         5005

70002       65.26       2012-10-05  3002         5001

 

For example:

Result
MAXIMUM
----------
5760.0


```sql
SELECT MAX(purch_amt) AS MAXIMUM
FROM orders;

```

**Output:**

<img width="852" height="422" alt="AdobeExpressPhotos_b05b538c566348009c2c018bb2a13198_CopyEdited" src="https://github.com/user-attachments/assets/4247e332-6105-43df-a65c-d57132045916" />


**Question 7**
---
Write a SQL query to find the total income of employees aged 40 or above.

Table: employee

name        type
----------  ----------
id          INTEGER
name        TEXT
age         INTEGER
city        TEXT
income      INTEGER
For example:

Result
total_income
------------
1800000


```sql
SELECT SUM(income) AS total_income
FROM employee
WHERE age >= 40;

```

**Output:**
<img width="852" height="426" alt="AdobeExpressPhotos_ddad173b18b1453da3f4e1e9edf72917_CopyEdited" src="https://github.com/user-attachments/assets/b4f783af-c218-43d3-bf91-03a8bd84280e" />


**Question 8**
---
Write the SQL query that accomplishes the grouping of data by joining date (jdate), calculates the total work hours for each date, and excludes dates where the total work hour sum is not greater than 40.

Sample table: employee1
<img width="1031" height="203" alt="unnamed" src="https://github.com/user-attachments/assets/b8c09c8e-3188-4547-a9f0-585773fc9adf" />




For example:

Result
jdate       SUM(workhour)
----------  -------------
2004.0      46
2006.0      46


```sql
SELECT jdate, SUM(workhour)
FROM employee1
GROUP BY jdate
HAVING SUM(workhour) > 40;

```

**Output:**

<img width="838" height="503" alt="AdobeExpressPhotos_937cc0d308ce44259be8ee009b9d52c2_CopyEdited" src="https://github.com/user-attachments/assets/74a30bd9-94a8-4b84-9efe-18be9ed3e51c" />


**Question 9**
---
Write the SQL query that achieves the grouping of data by city, calculates the average income for each city, and includes only those cities where the average income is greater than 500,000.

Sample table: employee
<img width="1011" height="215" alt="unnamed" src="https://github.com/user-attachments/assets/f3289d00-db2d-4010-8dca-fe398ed2f458" />




For example:

Result
city        AVG(income)
----------  -----------
Arizona     1000000.0
California  2650000.0
Florida     2675000.0


```sql
SELECT city, AVG(income)
FROM employee
GROUP BY city
HAVING AVG(income) > 500000;
```

**Output:**
<img width="851" height="566" alt="AdobeExpressPhotos_8f411059d44448d88075efa4701d1a1b_CopyEdited" src="https://github.com/user-attachments/assets/52248fdb-8dae-4b8c-9b69-dea74cc94316" />


**Question 10**
---
Write the SQL query that achieves the grouping of data by city, calculates the total income for each city, and includes only those cities where the total income sum is greater than 200,000.

Sample table: employee
<img width="1011" height="215" alt="unnamed" src="https://github.com/user-attachments/assets/db16e4ce-78f9-479f-8f9c-d7e4c9ca6bda" />




For example:

Result
city        Income
----------  ----------
Alaska      450000
Arizona     1000000
California  5300000
Florida     5350000
Georgia     250000

```sql
SELECT city, SUM(Income) AS Income
FROM employee
GROUP BY city
HAVING SUM(Income) > 200000;
```

**Output:**
<img width="844" height="675" alt="AdobeExpressPhotos_aea94cc3b0e248d9ac7cc11ad0e4238f_CopyEdited" src="https://github.com/user-attachments/assets/0e827d8a-8092-4680-a991-2c410e27663f" />


## RESULT
Thus, the SQL queries to implement aggregate functions, GROUP BY, and HAVING clause have been executed successfully.
