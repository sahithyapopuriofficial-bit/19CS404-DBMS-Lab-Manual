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
<img width="908" height="633" alt="image" src="https://github.com/user-attachments/assets/d4430c5c-2992-46f9-b900-548a70c05261" />


```
SELECT p.first_name,s.surgery_id,p.patient_id,s.surgeon_id,s.surgery_date FROM PATIENTS p INNER JOIN SURGERIES 
s ON p.patient_id=s.patient_id WHERE discharge_date BETWEEN '2024-03-01' AND '2024-03-31';
```

**Output:**

<img width="925" height="707" alt="image" src="https://github.com/user-attachments/assets/fa1f2f5c-509d-4ed2-a869-c36bae9eef1b" />


**Question 2**
---
<img width="936" height="792" alt="image" src="https://github.com/user-attachments/assets/af4826ae-fab0-4eaf-8b69-48f757eaddfd" />


```
SELECT c.cust_name AS 'Customer Name',c.city,s.name AS 'Salesman',s.commission FROM customer c 
INNER JOIN salesman s ON c.salesman_id=s.salesman_id;
```

**Output:**

<img width="548" height="835" alt="image" src="https://github.com/user-attachments/assets/807c915d-971f-4162-bfca-e504beaf0857" />


**Question 3**
---
<img width="740" height="532" alt="image" src="https://github.com/user-attachments/assets/59e8bd3a-f359-4b58-a8ac-4519c23ffe69" />


```
SELECT n.nurse_id,n.first_name,n.last_name,n.department_id,d.department_name FROM NURSES n INNER JOIN
DEPARTMENTS d ON n.department_id=d.department_id;
```

**Output:**

<img width="916" height="795" alt="image" src="https://github.com/user-attachments/assets/6d6e021d-36ae-44c9-894f-0f7f30bb4623" />


**Question 4**
---
<img width="908" height="753" alt="image" src="https://github.com/user-attachments/assets/82546f13-3ef2-4261-9da8-bd0915d80e18" />


```
SELECT c.cust_name,c.city,c.grade,s.name AS 'Salesman',s.city FROM customer c INNER JOIN 
salesman s ON c.salesman_id=s.salesman_id WHERE grade<300 ORDER BY customer_id;
```

**Output:**

<img width="677" height="831" alt="image" src="https://github.com/user-attachments/assets/b35b74ed-81b6-4490-9a84-03c571012710" />


**Question 5**
---
<img width="662" height="417" alt="image" src="https://github.com/user-attachments/assets/6bd67749-ea96-468e-8176-a478c62e12a5" />


```
SELECT p.patient_id,p.first_name,p.last_name,p.date_of_birth,p.admission_date,p.discharge_date,
a.doctor_id FROM PATIENTS p INNER JOIN APPOINTMENTS a ON p.patient_id=a.patient_id WHERE 
appointment_date BETWEEN '2024-01-01' AND '2024-01-31';
```

**Output:**

<img width="912" height="836" alt="image" src="https://github.com/user-attachments/assets/12d1b5a7-fa09-41e0-8afe-9ae6d35fafe7" />


**Question 6**
---
<img width="911" height="267" alt="image" src="https://github.com/user-attachments/assets/1b88bcb1-8cd7-4cd4-b4b8-a36c85c65e0b" />


```
SELECT s.name FROM Salesman s LEFT JOIN Customer c ON c.salesman_id=s.salesman_id WHERE c.city='New York';
```

**Output:**

<img width="521" height="513" alt="image" src="https://github.com/user-attachments/assets/1d78fd0d-b78d-45f8-b521-dae7342b658d" />


**Question 7**
---
<img width="815" height="377" alt="image" src="https://github.com/user-attachments/assets/9a83d426-1c8f-4570-9bc4-bf7906ce39fb" />


```
SELECT c.cust_name,s.commission FROM Customer c LEFT JOIN salesman s ON c.salesman_id=s.salesman_id;
```

**Output:**
<img width="460" height="827" alt="image" src="https://github.com/user-attachments/assets/33c554f6-41c2-4f3a-affd-429822593bea" />



**Question 8**
---
<img width="672" height="552" alt="image" src="https://github.com/user-attachments/assets/01ef4d15-433c-4607-a697-759e6d37daa8" />


```
SELECT c.cust_name AS 'Customer Name',c.city,s.name AS 'Salesman',s.commission FROM customer c 
INNER JOIN salesman s ON c.salesman_id=s.salesman_id WHERE commission>0.12;
```

**Output:**

<img width="672" height="845" alt="image" src="https://github.com/user-attachments/assets/ce90157b-bb34-49e6-a767-fdb4dd32697c" />


**Question 9**
---
<img width="818" height="515" alt="image" src="https://github.com/user-attachments/assets/7303011f-4b83-4537-8d78-e4974f004845" />


```
SELECT n.nurse_id,d.department_name FROM NURSES n INNER JOIN DEPARTMENTS d ON 
n.department_id=d.department_id WHERE first_name='David' AND last_name='Moore';
```

**Output:**

<img width="687" height="717" alt="image" src="https://github.com/user-attachments/assets/bc1d4982-2c69-4833-929d-627e0d715aae" />


**Question 10**
---
<img width="1017" height="613" alt="image" src="https://github.com/user-attachments/assets/63c63153-fc76-496d-bd45-3fd198c29b58" />


```
SELECT p.patient_id,p.first_name,p.last_name,p.date_of_birth,p.admission_date,p.discharge_date,
p.doctor_id FROM PATIENTS p INNER JOIN TEST_RESULTS t ON p.patient_id=t.patient_id WHERE 
test_date BETWEEN '2024-03-01' AND '2024-03-31';
```

**Output:**

<img width="832" height="828" alt="image" src="https://github.com/user-attachments/assets/fef982cf-55b3-4b37-b627-7aedae94b476" />

## MODULE COMPLETION SCREENSHOT
<img width="407" height="236" alt="image" src="https://github.com/user-attachments/assets/031a8bb7-9a78-40d3-828a-e78f3b7855c4" />


## RESULT
Thus, the SQL queries to implement different types of joins have been executed successfully.
