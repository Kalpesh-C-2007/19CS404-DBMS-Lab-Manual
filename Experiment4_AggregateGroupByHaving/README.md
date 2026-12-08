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

![alt text](image.png)

```
SELECT
    strftime('%Y-%m', Date) AS Month,
    COUNT(*) AS TotalRecords
FROM MedicalRecords
GROUP BY strftime('%Y-%m', Date)
ORDER BY Month;
```

**Output:**

![alt text](image-1.png)

**Question 2**

![alt text](image-2.png)

```
SELECT 
    Medication, 
    AVG(CAST(SUBSTR(Dosage, 1, INSTR(Dosage, ' ') - 1) AS REAL)) AS AvgDosage
FROM 
    Prescriptions
GROUP BY 
    Medication
ORDER BY 
    Medication ASC;
```

**Output:**

![alt text](image-3.png)

**Question 3**

![alt text](image-4.png)

```
UPDATE suppliers
SET supplier_name = 'A1 Suppliers'
WHERE supplier_id = 8;
```

**Output:**

![alt text](image-5.png)

**Question 4**

![alt text](image-6.png)

```
SELECT name, MAX(income) AS "max(income)"
FROM employee
WHERE city = 'California';
```

**Output:**

![alt text](image-7.png)

**Question 5**

![alt text](image-8.png)

```
SELECT AVG(income) AS avg_income
FROM employee
WHERE name LIKE 'A%';
```

**Output:**

![alt text](image-9.png)

**Question 6**

![alt text](image-10.png)

```
SELECT name, LENGTH(name) AS length
FROM customer
ORDER BY LENGTH(name) DESC
LIMIT 1;
```

**Output:**

![alt text](image-11.png)

**Question 7**

![alt text](image-12.png)

```
SELECT SUM(inventory) AS total_available_amount
FROM fruits
WHERE price > 0.5;
```

**Output:**

![alt text](image-13.png)

**Question 8**

![alt text](image-14.png)

```
SELECT (age / 5) * 5 AS age_group,
       MIN(age)
FROM customer1
GROUP BY (age / 5) * 5
HAVING MIN(age) < 25;
```

**Output:**

![alt text](image-15.png)

**Question 9**

![alt text](image-16.png)

```
SELECT age, AVG(income)
FROM employee
GROUP BY age
HAVING AVG(income) BETWEEN 300000 AND 500000;
```

**Output:**

![alt text](image-17.png)

**Question 10**

![alt text](image-18.png)

```
DELETE FROM Doctors
WHERE last_name IS NULL;
```

**Output:**

![alt text](image-19.png)


## RESULT
Thus, the SQL queries to implement aggregate functions, GROUP BY, and HAVING clause have been executed successfully.
