# Experiment 2: DDL Commands

## AIM
To study and implement DDL commands and different types of constraints.

## THEORY

### 1. CREATE
Used to create a new relation (table).

**Syntax:**
```sql
CREATE TABLE (
  field_1 data_type(size),
  field_2 data_type(size),
  ...
);
```
### 2. ALTER
Used to add, modify, drop, or rename fields in an existing relation.
(a) ADD
```sql
ALTER TABLE std ADD (Address CHAR(10));
```
(b) MODIFY
```sql
ALTER TABLE relation_name MODIFY (field_1 new_data_type(size));
```
(c) DROP
```sql
ALTER TABLE relation_name DROP COLUMN field_name;
```
(d) RENAME
```sql
ALTER TABLE relation_name RENAME COLUMN old_field_name TO new_field_name;
```
### 3. DROP TABLE
Used to permanently delete the structure and data of a table.
```sql
DROP TABLE relation_name;
```
### 4. RENAME
Used to rename an existing database object.
```sql
RENAME TABLE old_relation_name TO new_relation_name;
```
### CONSTRAINTS
Constraints are used to specify rules for the data in a table. If there is any violation between the constraint and the data action, the action is aborted by the constraint. It can be specified when the table is created (using CREATE TABLE) or after it is created (using ALTER TABLE).
### 1. NOT NULL
When a column is defined as NOT NULL, it becomes mandatory to enter a value in that column.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) NOT NULL
);
```
### 2. UNIQUE
Ensures that values in a column are unique.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) UNIQUE
);
```
### 3. CHECK
Specifies a condition that each row must satisfy.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) CHECK (logical_expression)
);
```
### 4. PRIMARY KEY
Used to uniquely identify each record in a table.
Properties:
Must contain unique values.
Cannot be null.
Should contain minimal fields.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) PRIMARY KEY
);
```
### 5. FOREIGN KEY
Used to reference the primary key of another table.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size),
  FOREIGN KEY (column_name) REFERENCES other_table(column)
);
```
### 6. DEFAULT
Used to insert a default value into a column if no value is specified.

Syntax:
```sql
CREATE TABLE Table_Name (
  col_name1 data_type,
  col_name2 data_type,
  col_name3 data_type DEFAULT 'default_value'
);
```

**Question 1**
--
Create a new table named contacts with the following specifications:
contact_id as INTEGER and primary key.
first_name as TEXT and not NULL.
last_name as TEXT and not NULL.
email as TEXT.
phone as TEXT and not NULL with a check constraint to ensure the length of phone is at least 10 characters.

```sql
CREATE TABLE contacts (
contact_id INTEGER PRIMARY KEY,
first_name  TEXT NOT NULL,
last_name TEXT NOT NULL,
email TEXT,
phone TEXT NOT NULL CHECK (LENGTH(phone) >= 10)
);

```

**Output:**
<img width="1829" height="264" alt="AdobeExpressPhotos_a5fc9ec3a1b84340bbd91a84feb40172_CopyEdited" src="https://github.com/user-attachments/assets/9ea14386-878c-4a8b-a703-d764241bdecc" />


**Question 2**
---
Write an SQL query to add two new columns, department_id and manager_id, to the table employee with datatype of INTEGER. The manager_id column should have a default value of NULL.

```sql
ALTER TABLE employee
ADD COLUMN department_id INTEGER;
ALTER TABLE employee
ADD COLUMN manager_id INTEGER DEFAULT NULL;

```

**Output:**
<img width="1857" height="412" alt="AdobeExpressPhotos_c2cf6a60d18a464aa5bfae412957404c_CopyEdited" src="https://github.com/user-attachments/assets/e9df42ca-d7fa-479a-b8a3-d64dd8cbaab3" />


**Question 3**
---
Create a table named Customers with the following columns:

CustomerID as INTEGER
Name as TEXT
Email as TEXT
JoinDate as DATETIME



```sql
CREATE TABLE Customers(
CustomerID INTEGER,
Name TEXT,
Email TEXT,
JoinDate DATETIME);

```

**Output:**
<img width="1887" height="410" alt="AdobeExpressPhotos_4fa994e6161e461ea825ac4bbe7ac6f5_CopyEdited" src="https://github.com/user-attachments/assets/8bcd73cb-c300-4942-8548-0b5141fb8922" />


**Question 4**
---
Create a new table named item with the following specifications and constraints:
item_id as TEXT and as primary key.
item_desc as TEXT.
rate as INTEGER.
icom_id as TEXT with a length of 4.
icom_id is a foreign key referencing com_id in the company table.
The foreign key should set NULL on updates and deletes.
item_desc and rate should not accept NULL.

```sql
CREATE TABLE item(
item_id TEXT PRIMARY KEY,
item_desc TEXT NOT NULL,
rate INTEGER NOT NULL,
icom_id TEXT CHECK(LENGTH(icom_id)=4),
FOREIGN KEY (icom_id) REFERENCES company(com_id)
ON UPDATE SET NULL
ON DELETE SET NULL
);

```

**Output:**
<img width="1781" height="448" alt="AdobeExpressPhotos_ea281f1389184f4a81fd405f372d3eee_CopyEdited" src="https://github.com/user-attachments/assets/41013cc3-b4d2-4862-ab67-3605b95d4a02" />


**Question 5**
---
Write a SQL query to Rename the "city" column to "location" in the "customer" table.

Sample table: customer

 customer_id |   cust_name    |    city    | grade | salesman_id 
-------------+----------------+------------+-------+-------------
        3002 | Nick Rimando   | New York   |   100 |        5001
        3007 | Brad Davis     | New York   |   200 |        5001
        3005 | Graham Zusi    | California |   200 |        5002
```sql
ALTER TABLE customer
RENAME COLUMN city TO location;
```

**Output:**
<img width="1893" height="359" alt="AdobeExpressPhotos_3f5e6702ea65413ca39617f9d9ae802f_CopyEdited" src="https://github.com/user-attachments/assets/3ed7adc1-281c-4acc-b733-9737e90d7122" />


**Question 6**
---
Create a table named Products with the following constraints:

ProductID should be the primary key.
ProductName should be NOT NULL.
Price is of real datatype and should be greater than 0.
Stock is of integer datatype and should be greater than or equal to 0.

```sql
CREATE TABLE Products(
ProductID PRIMARY KEY,
ProductName NOT NULL,
Price REAL CHECK(Price > 0),
Stock INTEGER CHECK(Stock >= 0)
);
```

**Output:**
<img width="1407" height="291" alt="AdobeExpressPhotos_05b711b819e8482787c6afb07062b1be_CopyEdited" src="https://github.com/user-attachments/assets/49cb629a-b389-4807-b09a-e22dcfa8efeb" />


**Question 7**
---
Insert all books from Out_of_print_books into Books

Table attributes are ISBN, Title, Author, Publisher, YearPublished

```sql
INSERT INTO Books (ISBN, Title, Author, Publisher, YearPublished)
SELECT ISBN, Title, Author, Publisher, YearPublished 
FROM Out_of_print_books;

```

**Output:**
<img width="1793" height="314" alt="AdobeExpressPhotos_bd4d45be4ffa49d2b6fa9367bef0b334_CopyEdited" src="https://github.com/user-attachments/assets/7662e43e-4c97-4b93-9d10-834171af3535" />


**Question 8**
---
Insert the following students into the Student_details table:
RollNo      Name        Gender      Subject     MARKS
----------  ----------  ----------  ----------  ----------
202            Ella King         F           Chemistry   87
203            James Bond   M          Literature    78

```sql
INSERT INTO Student_details(RollNo, Name, Gender, Subject, MARKS)
VALUES
(202, 'Ella King', 'F', 'Chemistry', 87),
(203, 'James Bond', 'M', 'Literature', 78);
```

**Output:**
<img width="1891" height="357" alt="AdobeExpressPhotos_0ef94cf67cad45028916f308f4443fd4_CopyEdited" src="https://github.com/user-attachments/assets/b66379ca-7c6b-432b-b7e0-bf1992131ea7" />


**Question 9**
---
Insert a new product with ProductID 101, Name Laptop, Category Electronics, Price 1500, and Stock 50 into the Products table.

```sql
INSERT INTO Products (ProductID, Name, Category, Price, Stock)
VALUES(101, 'Laptop', 'Electronics', 1500, 50);

```

**Output:**
<img width="1855" height="258" alt="AdobeExpressPhotos_ad09b89304614bffa4de4a0c3eb47c6b_CopyEdited" src="https://github.com/user-attachments/assets/c2802954-8963-4d30-ba87-2bc2c9de9cb2" />

**Question 10**
---
Create a table named Invoices with the following constraints:
InvoiceID as INTEGER should be the primary key.
InvoiceDate as DATE.
Amount as REAL should be greater than 0.
DueDate as DATE should be greater than the InvoiceDate.
OrderID as INTEGER should be a foreign key referencing Orders(OrderID).

```sql
CREATE TABLE Invoices(
InvoiceID INTEGER PRIMARY KEY,
InvoiceDate DATE,
Amount REAL CHECK(Amount > 0),
DueDate DATE CHECK(DueDate > InvoiceDate),
OrderID INTEGER,
FOREIGN KEY (OrderID) REFERENCES Orders("OrderID")
);

```

**Output:**
<img width="1860" height="258" alt="AdobeExpressPhotos_77edcd06e3564c759e4fa37255171799_CopyEdited" src="https://github.com/user-attachments/assets/efb6c205-07a4-4f44-8f6d-9702c8804791" />



## RESULT
Thus, the SQL queries to implement different types of constraints and DDL commands have been executed successfully.
