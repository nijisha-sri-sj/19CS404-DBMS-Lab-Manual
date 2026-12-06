# Experiment 3: DML Commands

## AIM
To study and implement DML (Data Manipulation Language) commands.

## THEORY

### 1. INSERT INTO
Used to add records into a relation.
These are three type of INSERT INTO queries which are as
A)Inserting a single record
**Syntax (Single Row):**
```sql
INSERT INTO table_name (field_1, field_2, ...) VALUES (value_1, value_2, ...);
```
**Syntax (Multiple Rows):**
```sql
INSERT INTO table_name (field_1, field_2, ...) VALUES
(value_1, value_2, ...),
(value_3, value_4, ...);
```
**Syntax (Insert from another table):**
```sql
INSERT INTO table_name SELECT * FROM other_table WHERE condition;
```
### 2. UPDATE
Used to modify records in a relation.
Syntax:
```sql
UPDATE table_name SET column1 = value1, column2 = value2 WHERE condition;
```
### 3. DELETE
Used to delete records from a relation.
**Syntax (All rows):**
```sql
DELETE FROM table_name;
```
**Syntax (Specific condition):**
```sql
DELETE FROM table_name WHERE condition;
```
### 4. SELECT
Used to retrieve records from a table.
**Syntax:**
```sql
SELECT column1, column2 FROM table_name WHERE condition;
```
**Question 1**
--
<img width="836" height="255" alt="438746915-27a2402a-b3f1-4d37-aea8-9cdcab8104f4" src="https://github.com/user-attachments/assets/244677c4-233a-4ff2-bade-3deed99355c6" />
```sql
UPDATE Products
SET sell_price =sell_price*1.10
WHERE category='Bakery'
```

**Output:**
<img width="1246" height="410" alt="438747155-6046fbd6-d8c4-42dd-a28d-c3a1e4845390" src="https://github.com/user-attachments/assets/abb2cd39-10cd-488d-8d14-891d02e353fc" />




**Question 2**
---
<img width="1126" height="455" alt="438747424-7d87e11d-78b1-4519-92ce-d21ca723ff69" src="https://github.com/user-attachments/assets/ed7eaea7-3942-4eed-bb08-a524ad0fb57e" />
```sql
UPDATE PRODUCTS
SET reorder_lvl = reorder_lvl* 0.7
WHERE product_name LIKE '%cream%' AND quantity>reorder_lvl


```

**Output:**
<img width="1247" height="389" alt="438747587-56e21be8-4272-472d-add1-99beee9214ec" src="https://github.com/user-attachments/assets/946e9f99-1f09-4e40-b5b0-43f5a442feb5" />



**Question 3**
---
 <img width="625" height="168" alt="438747668-0ff8a38d-c2ce-4163-9614-58f51623d340" src="https://github.com/user-attachments/assets/e5af6bfc-556c-481d-b1b4-67dcd6f51e3a" />



```sql
UPDATE products
SET availability=availability*2
WHERE  product_id = 1
```

**Output:**

<img width="1246" height="167" alt="438747853-a2a7e014-d957-4cce-98e9-2ec9f9dae3dc" src="https://github.com/user-attachments/assets/61c0c311-c7e0-4d00-bd3f-f06fd45933fe" />





**Question 4**
---
<img width="1062" height="467" alt="438748007-9c9ebea3-7931-4357-bb78-3cf2e003bb33" src="https://github.com/user-attachments/assets/5f2aee53-bb05-4009-8dab-460328b358e1" />


```sql
UPDATE Employees
SET salary=8000
WHERE employee_id=105



```

**Output:**
<img width="1250" height="177" alt="438748190-3294f976-b436-43d9-a26d-edc7217a106b" src="https://github.com/user-attachments/assets/0b8887c8-8ab2-4c6c-bd19-36e571c2cb7d" />




**Question 5**
---
<img width="1268" height="220" alt="438748380-1c9459c5-1ca9-4dc3-9c1a-27ca47a551f7" src="https://github.com/user-attachments/assets/73325ee0-e847-4dd2-aa2d-18606e8fbb29" />




```sql
DELETE FROM customer
WHERE GRADE != 3
```

**Output:**
<img width="908" height="418" alt="438748772-46e42085-4299-4065-9714-872a9a648f64" src="https://github.com/user-attachments/assets/cc0d1b13-9195-4bf4-931e-7483dd75482f" />



**Question 6**
---
<img width="708" height="436" alt="438748987-12deeb76-bd5c-47f4-85cf-bc0bc55d22da" src="https://github.com/user-attachments/assets/645892f4-3533-41a3-ab08-5971cfbcc0f1" />




```sql
DELETE FROM Doctors 
WHERE last_name IS NULL
```

**Output:**
<img width="1078" height="554" alt="438749224-208071c2-42ab-4e4e-8299-3eb766aa144e" src="https://github.com/user-attachments/assets/797907b5-b16b-40eb-97b2-a2d0614bb30a" />




**Question 7**
---

<img width="1272" height="376" alt="438749352-4af5cc53-bee9-4de5-8d0c-80c40a08d3ce" src="https://github.com/user-attachments/assets/42f76330-df9e-4b9c-9d61-86b8785dd8a5" />




```sql
DELETE FROM customer 
WHERE CUST_COUNTRY NOT IN ('India', 'USA')
```

**Output:**
<img width="1246" height="426" alt="438749600-8adb8591-6f30-41f3-afd8-e302a2591a27" src="https://github.com/user-attachments/assets/cc706099-5b48-4610-b0d6-98560050b160" />




**Question 8**
---


<img width="818" height="366" alt="438749853-0d916e13-889b-4d70-9a24-4e7b1e9ebcba" src="https://github.com/user-attachments/assets/53f92576-9e08-4f8d-ae0d-94ca4c6d1f9c" />

```sql
SELECT * FROM EmployeePosition
ORDER BY SALARY DESC LIMIT 3

```

**Output:**

<img width="1034" height="203" alt="438750142-0de0461d-1a42-4852-a93f-8de83ac1d407" src="https://github.com/user-attachments/assets/d96959b4-7ad0-47d8-9fd9-96002753868d" />

**Question 9**
---

<img width="757" height="434" alt="438750495-e776eef3-049f-4210-9b58-3b10d713a5e2" src="https://github.com/user-attachments/assets/8d472d78-d94b-4c79-bdfb-b62057abb8e4" />




```sql
SELECT patient_id,first_name,admission_date,discharge_date FROM Patients
WHERE admission_date =  discharge_date


```

**Output:**

<img width="1246" height="263" alt="438750677-ab0de0da-30d1-45c1-84c7-9bab11ea1d25" src="https://github.com/user-attachments/assets/d8b69ed1-4cba-40ad-903c-1da1ccce61b0" />

**Question 10**
---
<img width="1269" height="474" alt="438751017-45ac9bc3-d6ec-4394-ac29-1d5d5f431630" src="https://github.com/user-attachments/assets/e0a2be6d-a75d-4f1d-b519-8862cd28a8ac" />

```sql
SELECT * FROM orders
WHERE purch_amt BETWEEN 500 AND 4000 AND purch_amt NOT IN (948.50,1983.43)
```






**Output:**
<img width="1248" height="292" alt="438751208-b1b5742d-a4e5-4a41-af39-6b53c4e1ffb9" src="https://github.com/user-attachments/assets/19c91ba5-b510-4320-ab70-dc778a4a51bb" />


## RESULT
Thus, the SQL queries to implement DML commands have been executed successfully.
