# Experiment 5: Subqueries and Views

## AIM
To study and implement subqueries and views.

## THEORY

### Subqueries
A subquery is a query inside another SQL query and is embedded in:
- WHERE clause
- HAVING clause
- FROM clause

**Types:**
- **Single-row subquery**:
  Sub queries can also return more than one value. Such results should be made use along with the operators in and any.
- **Multiple-row subquery**:
  Here more than one subquery is used. These multiple sub queries are combined by means of ‘and’ & ‘or’ keywords.
- **Correlated subquery**:
  A subquery is evaluated once for the entire parent statement whereas a correlated Sub query is evaluated once per row processed by the parent statement.

**Example:**
```sql
SELECT * FROM employees
WHERE salary > (SELECT AVG(salary) FROM employees);
```
### Views
A view is a virtual table based on the result of an SQL SELECT query.
**Create View:**
```sql
CREATE VIEW view_name AS
SELECT column1, column2 FROM table_name WHERE condition;
```
**Drop View:**
```sql
DROP VIEW view_name;
```

**Question 1**
--
<img width="842" height="457" alt="image" src="https://github.com/user-attachments/assets/e26c5a3e-f56b-4a08-abd3-758e03473961" />


```
SELECT * FROM customer WHERE city!='Chennai' GROUP BY city ORDER BY id;
```

**Output:**

<img width="820" height="827" alt="image" src="https://github.com/user-attachments/assets/7a05472d-432b-4fd3-9ec2-c5ec7606a671" />


**Question 2**
---
<img width="697" height="485" alt="image" src="https://github.com/user-attachments/assets/cf651524-f490-4d86-ac21-0454fe7a7bfb" />


```
SELECT * FROM CUSTOMERS WHERE SALARY<2500;
```

**Output:**

<img width="932" height="692" alt="image" src="https://github.com/user-attachments/assets/da5f6de8-a57f-478f-a541-579ed846ae26" />


**Question 3**
---
<img width="922" height="593" alt="image" src="https://github.com/user-attachments/assets/6ae115de-0fda-461c-8161-ef954d382f59" />


```
SELECT ord_no,purch_amt,ord_date,customer_id,salesman_id FROM orders WHERE salesman_id=(SELECT 
salesman_id FROM 
salesman WHERE name='Paul Adam');
```

**Output:**

<img width="1042" height="703" alt="image" src="https://github.com/user-attachments/assets/7d9f2abc-4cce-4415-aff3-1af2c03be242" />


**Question 4**
---
<img width="875" height="557" alt="image" src="https://github.com/user-attachments/assets/80bea024-9933-4443-b16c-d9d5a0122432" />


```
SELECT * FROM CUSTOMERS WHERE SALARY=1500;
```

**Output:**

<img width="1245" height="686" alt="image" src="https://github.com/user-attachments/assets/af307c46-8759-4834-8c45-853feb4f5580" />


**Question 5**
---
<img width="911" height="537" alt="image" src="https://github.com/user-attachments/assets/fc51890e-a528-4453-b020-e34cb382f485" />


```
SELECT * FROM Medications WHERE dosage=(SELECT MIN(dosage) FROM Medications);
```

**Output:**

<img width="957" height="515" alt="image" src="https://github.com/user-attachments/assets/9cf2d156-8ffc-42df-84e7-1119e549a5ec" />


**Question 6**
---
<img width="1177" height="588" alt="image" src="https://github.com/user-attachments/assets/cefc3c14-5ba4-4179-adf2-d0f4e018be17" />


```
SELECT name,city FROM customer WHERE city IN('Bangalore','Chandigarh');
```

**Output:**

<img width="628" height="765" alt="image" src="https://github.com/user-attachments/assets/256663f4-ff63-4a63-9934-d632d835c684" />


**Question 7**
---
<img width="1002" height="798" alt="image" src="https://github.com/user-attachments/assets/634c4be0-1256-45c3-a130-3abe0e9d0b34" />


```
SELECT * FROM CUSTOMERS WHERE AGE<30;
```

**Output:**

<img width="1237" height="748" alt="image" src="https://github.com/user-attachments/assets/5e183aef-f5c5-4f77-bfec-6d5f49cc6de5" />


**Question 8**
---
<img width="797" height="547" alt="image" src="https://github.com/user-attachments/assets/9ff57037-3989-498b-9969-0e5b6ad8c372" />


```
SELECT o.ord_no,o.purch_amt,o.ord_date,o.customer_id,s.salesman_id from salesman s INNER JOIN orders o 
ON s.salesman_id=o.salesman_id WHERE s.city='London';
```

**Output:**

<img width="1027" height="768" alt="image" src="https://github.com/user-attachments/assets/2e0264c4-26eb-4455-af70-5891501b78ab" />


**Question 9**
---
<img width="1027" height="582" alt="image" src="https://github.com/user-attachments/assets/9c19dc63-6182-4c46-b3ce-0cafaecb2967" />


```
SELECT student_name,grade FROM GRADES WHERE(subject,grade)IN(SELECT subject,MAX(grade) FROM GRADES GROUP BY subject);
```

**Output:**

<img width="941" height="807" alt="image" src="https://github.com/user-attachments/assets/bdc43378-9b4a-4c4d-bbcf-ae369f2f81b3" />


**Question 10**
---
<img width="1206" height="695" alt="image" src="https://github.com/user-attachments/assets/b42e66a6-13e5-4da7-8d8a-ab65e39e6e5d" />


```
SELECT * FROM GRADES WHERE(subject,grade) IN (SELECT subject,MAX(grade) FROM GRADES GROUP BY subject);
```

**Output:**

<img width="1038" height="842" alt="image" src="https://github.com/user-attachments/assets/04f4dcc6-f842-48ae-a6dd-f5c10ee0aae5" />

## MODULE COMPLETION SCREENSHOT
<img width="586" height="301" alt="image" src="https://github.com/user-attachments/assets/b015213c-e8b5-4fee-8bb2-6de68d718256" />

## RESULT
Thus, the SQL queries to implement subqueries and views have been executed successfully.
