# Experiment 6: Joins

## AIM
To study and implement different types of joins.

## THEORY

SQL Joins are used to combine records from two or more tables based on a related column.

### 1. INNER JOIN
Returns records with matching values in both tables.

**Syntax:**
```sql
SELECT columns
FROM table1
INNER JOIN table2
ON table1.column = table2.column;
```

### 2. LEFT JOIN
Returns all records from the left table, and matched records from the right.

**Syntax:**

```sql
SELECT columns
FROM table1
LEFT JOIN table2
ON table1.column = table2.column;
```
### 3. RIGHT JOIN
Returns all records from the right table, and matched records from the left.

**Syntax:**

```sql
SELECT columns
FROM table1
RIGHT JOIN table2
ON table1.column = table2.column;
```
### 4. FULL OUTER JOIN
Returns all records when there is a match in either left or right table.

**Syntax:**

```sql
SELECT columns
FROM table1
FULL OUTER JOIN table2
ON table1.column = table2.column;
```

**Question 1**
--
From the following tables write a SQL query to find salespeople who received commissions of more than 12 percent from the company.
Return Customer Name, customer city, Salesman, commission.
Sample table: customer
customer_id | cust_name | city | grade | salesman_id
-------------+----------------+------------+-------+-------------
3002 | Nick Rimando | New York | 100 | 5001
3007 | Brad Davis | New York | 200 | 5001
3005 | Graham Zusi | California | 200 | 5002
3008 | Julian Green | London | 300 | 5002
3004 | Fabian Johnson | Paris | 300 | 5006
3009 | Geoff Cameron | Berlin | 100 | 5003
3003 | Jozy Altidor | Moscow | 200 | 5007
3001 | Brad Guzan | London | | 5005
Sample table: salesman
salesman_id | name | city | commission
-------------+------------+----------+------------
5001 | James Hoog | New York | 0.15
5002 | Nail Knite | Paris | 0.13
5005 | Pit Alex | London | 0.11
5006 | Mc Lyon | Paris | 0.14
5007 | Paul Adam | Rome | 0.13
5003 | Lauson Hen | San Jose | 0.12

```sql
SELECT
 c.cust_name AS "Customer Name",
 c.city,
 s.name AS "Salesman",
 s.commission
FROM customer c
INNER JOIN salesman s
ON c.salesman_id = s.salesman_id
WHERE s.commission > 0.12;

```

**Output:**
<img width="482" height="398" alt="image" src="https://github.com/user-attachments/assets/f814664b-6a03-4407-a747-5287f342626a" />




**Question 2**
---
<img width="456" height="140" alt="image" src="https://github.com/user-attachments/assets/0714f329-3035-4302-8129-8b7681862ff9" />


```sql
SELECT s.*
FROM salesman s
LEFT JOIN customer c
ON s.salesman_id = c.salesman_id
WHERE c.cust_name = 'Fabian Johns';
```

**Output:**
<img width="480" height="257" alt="image" src="https://github.com/user-attachments/assets/e2de2f73-3490-4fe2-9cf3-2f1d085fcd7c" />


**Question 3**
---<img width="478" height="415" alt="image" src="https://github.com/user-attachments/assets/56949483-e285-4427-a142-1d093da7a801" />


```sql
SELECT
 o.ord_no,
 o.purch_amt,
 o.ord_date,
 c.cust_name,
 c.city AS customer_city,
 c.grade,
 s.name AS salesman_name,
 s.city AS salesman_city,
 s.commission
FROM orders o
INNER JOIN customer c
ON o.customer_id = c.customer_id
INNER JOIN salesman s
ON o.salesman_id = s.salesman_id;
```

**Output:**
<img width="587" height="624" alt="image" src="https://github.com/user-attachments/assets/ed2e2bd2-c84d-4e13-a70e-957d0639dc8e" />


**Question 4**
---
<img width="564" height="190" alt="image" src="https://github.com/user-attachments/assets/b1460de5-bc7f-453b-aeab-6205c6cc14d6" />


```sql
SELECT c.*
FROM customer c
LEFT JOIN orders o
ON c.customer_id = o.customer_id
WHERE o.ord_date BETWEEN '2012-07-01' AND '2012-07-30';
```

**Output:**
<img width="582" height="307" alt="image" src="https://github.com/user-attachments/assets/3b3c55c7-8cce-42a9-b769-3e67a3657c47" />


**Question 5**
---
<img width="578" height="395" alt="image" src="https://github.com/user-attachments/assets/a1bae0f6-78c3-45b9-b0e1-92fb83fd22a5" />


```sql
SELECT
 p.first_name AS patient_name,
 d.specialization AS Doctor_specialization
FROM patients p
INNER JOIN doctors d
ON p.doctor_id = d.doctor_id
WHERE p.admission_date BETWEEN '2024-01-01' AND '2024-01-31';
```

**Output:**
<img width="587" height="191" alt="image" src="https://github.com/user-attachments/assets/472d201f-b394-42fd-b9ef-587562b5f8ab" />


**Question 6**
---
<img width="580" height="342" alt="image" src="https://github.com/user-attachments/assets/9f8d6b00-1f2d-447c-9087-5609bc14d043" />


```sql
SELECT t.*
FROM test_results t
INNER JOIN patients p
ON t.patient_id = p.patient_id
WHERE p.first_name = 'Alice';
 
```

**Output:**
<img width="575" height="254" alt="image" src="https://github.com/user-attachments/assets/40f57468-e408-4ebe-b05e-b47271ebe7ff" />



**Question 7**
---
<img width="573" height="458" alt="image" src="https://github.com/user-attachments/assets/53c66056-3600-4ecd-9bd2-2bc8de5a8231" />


```sql
SELECT
 c.cust_name AS "Customer Name",
 c.city AS city,
 s.name AS Salesman,
 s.city AS city,
 s.commission
FROM customer c
INNER JOIN salesman s
ON c.salesman_id = s.salesman_id
WHERE c.city <> s.city
AND s.commission > 0.12;
1
```

**Output:**
<img width="579" height="554" alt="image" src="https://github.com/user-attachments/assets/23e093f1-ad2a-4529-9a4b-364622113280" />



**Question 8**
---
<img width="584" height="488" alt="image" src="https://github.com/user-attachments/assets/38e2a614-a8de-4322-8702-40fb0d741917" />


```sql
SELECT
 c.cust_name AS "Customer Name",
 c.city,
 s.name AS Salesman,
 s.commission
FROM customer c
INNER JOIN salesman s
ON c.salesman_id = s.salesman_id;
```

**Output:**
<img width="588" height="554" alt="image" src="https://github.com/user-attachments/assets/c0f323f5-2054-4f1f-9245-e6dfcc6452a1" />


**Question 9**
---
<img width="591" height="489" alt="image" src="https://github.com/user-attachments/assets/21d527f0-8378-48ec-8642-01c398e2b606" />


```sql
SELECT
 o.ord_no,
 o.purch_amt,
 c.cust_name,
 c.city
FROM orders o
INNER JOIN customer c
ON o.customer_id = c.customer_id
WHERE o.purch_amt BETWEEN 500 AND 2000
```

**Output:**
<img width="579" height="337" alt="image" src="https://github.com/user-attachments/assets/d0676c7a-2789-4ed2-9e53-b17168b357f5" />

**Question 10**
---
<img width="557" height="391" alt="image" src="https://github.com/user-attachments/assets/ae479bef-5a4f-4d2f-9d4c-06ec58729908" />


```sql
SELECT
 p.first_name,
 p.last_name
FROM patients p
INNER JOIN surgeries s
ON p.patient_id = s.patient_id
WHERE s.surgery_date BETWEEN '2024-01-01' AND '2024-01-31';
```

**Output:**
<img width="590" height="131" alt="image" src="https://github.com/user-attachments/assets/d67997a5-8473-4374-901d-332327260f9c" />



## RESULT
Thus, the SQL queries to implement different types of joins have been executed successfully.
