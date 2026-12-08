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
---
<img width="1112" height="608" alt="image" src="https://github.com/user-attachments/assets/4b64c14f-4844-4bd7-8e5f-cf67d9f91bae" />


```
SELECT 
    customer.cust_name AS "Customer Name", 
    customer.city AS "city", 
    salesman.name AS "Salesman", 
    salesman.commission
FROM 
    customer
JOIN 
    salesman
ON 
    customer.salesman_id = salesman.salesman_id
WHERE 
    salesman.commission > 0.12;
```

**Output:**

<img width="885" height="467" alt="image" src="https://github.com/user-attachments/assets/b7c245ba-1f88-4297-a126-541d88f9daec" />


**Question 2**
---
<img width="1333" height="448" alt="image" src="https://github.com/user-attachments/assets/31619b05-249d-4a5d-8966-ff6ba8401f39" />


```
SELECT 
    patients.date_of_birth, 
    appointments.*
FROM 
    patients
JOIN 
    appointments
ON 
    patients.patient_id = appointments.patient_id
WHERE 
    patients.first_name = 'Alice';
```

**Output:**
<img width="1143" height="220" alt="image" src="https://github.com/user-attachments/assets/e74c1f25-d15d-4218-86fb-6d3b5a0726e9" />

**Question 3**
---
<img width="890" height="655" alt="image" src="https://github.com/user-attachments/assets/434cb7ee-22e4-434f-a20d-ea558abd2fa0" />


```
SELECT 
    orders.ord_no, 
    orders.ord_date, 
    orders.purch_amt, 
    customer.cust_name AS "Customer Name", 
    customer.grade, 
    salesman.name AS "Salesman", 
    salesman.commission
FROM 
    orders
JOIN 
    customer ON orders.customer_id = customer.customer_id
JOIN 
    salesman ON orders.salesman_id = salesman.salesman_id;
```

**Output:**
<img width="1318" height="761" alt="image" src="https://github.com/user-attachments/assets/66c84c7f-e33d-45cd-8e38-e21dbcbc9cb7" />


**Question 4**
---
<img width="1215" height="385" alt="image" src="https://github.com/user-attachments/assets/1bb6550b-9949-47ca-81c0-dc7d228a9a15" />


```
SELECT 
    customer.cust_name, 
    customer.city, 
    customer.grade, 
    salesman.name AS "Salesman", 
    salesman.city AS "city"
FROM 
    customer
JOIN 
    salesman ON customer.salesman_id = salesman.salesman_id
WHERE 
    customer.grade < 300
ORDER BY 
    customer.customer_id ASC;
```

**Output:**
<img width="1026" height="462" alt="image" src="https://github.com/user-attachments/assets/3f5460b2-15da-4eb7-9372-437fb0358cf6" />


**Question 5**
---
<img width="1297" height="273" alt="image" src="https://github.com/user-attachments/assets/14ab263a-f620-479a-adb0-a03c22828088" />


```
SELECT 
    s.name
FROM 
    salesman AS s
LEFT JOIN 
    customer AS c ON s.salesman_id = c.salesman_id
WHERE 
    c.city = 'London';
```

**Output:**
<img width="270" height="267" alt="image" src="https://github.com/user-attachments/assets/5eda9efc-cefb-47d9-8909-edc79be298af" />


**Question 6**
---
<img width="971" height="259" alt="image" src="https://github.com/user-attachments/assets/99fa1e35-689a-46b0-a211-33199473152e" />


```
SELECT 
    c.cust_name
FROM 
    customer AS c
LEFT JOIN 
    orders AS o ON c.customer_id = o.customer_id;
```

**Output:**
<img width="274" height="759" alt="image" src="https://github.com/user-attachments/assets/dafd57cb-b1fa-4f91-95eb-8b6cb1b2174d" />


**Question 7**
---
<img width="1560" height="360" alt="image" src="https://github.com/user-attachments/assets/e1212763-21ba-430c-a79c-0f194e50f7d4" />


```
SELECT 
    p.first_name AS patient_name, 
    t.*
FROM 
    patients AS p
INNER JOIN 
    test_results AS t ON p.patient_id = t.patient_id;
```

**Output:**
<img width="1370" height="367" alt="image" src="https://github.com/user-attachments/assets/3485566d-25b0-4039-8c3b-4a69b0165965" />


**Question 8**
---
<img width="1154" height="459" alt="image" src="https://github.com/user-attachments/assets/d8452e63-4407-45ce-936e-3a32efe63cd1" />


```
SELECT 
    c.cust_name, 
    c.city AS city, 
    c.grade, 
    s.name AS Salesman, 
    s.city AS city
FROM 
    customer c
LEFT JOIN 
    salesman s 
ON 
    c.salesman_id = s.salesman_id
ORDER BY 
    c.customer_id ASC;
```

**Output:**
<img width="1202" height="657" alt="image" src="https://github.com/user-attachments/assets/73641377-3962-4ebb-ae44-ddd3eebb484f" />


**Question 9**
---
<img width="1300" height="435" alt="image" src="https://github.com/user-attachments/assets/c76d97ed-42fb-4399-a8c5-0edad8bc9d74" />


```
SELECT 
    p.admission_date, 
    s.surgery_date
FROM 
    patients p
INNER JOIN 
    surgeries s 
ON 
    p.patient_id = s.patient_id;
```

**Output:**
<img width="555" height="368" alt="image" src="https://github.com/user-attachments/assets/b6b7ba67-2127-4c56-ba4d-87055769ad92" />


**Question 10**
---
<img width="1041" height="464" alt="image" src="https://github.com/user-attachments/assets/dbe9ef9a-a88b-4959-b5ae-8dd67a2f8c18" />


```
SELECT 
    c.cust_name AS "Customer Name", 
    c.city, 
    s.name AS "Salesman", 
    s.commission
FROM 
    customer c
JOIN 
    salesman s 
ON 
    c.salesman_id = s.salesman_id;
```

**Output:**
<img width="1037" height="660" alt="image" src="https://github.com/user-attachments/assets/4de901d3-64a0-4761-b350-445a260cbe57" />



## RESULT
Thus, the SQL queries to implement different types of joins have been executed successfully.
