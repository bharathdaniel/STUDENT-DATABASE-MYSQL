
---

# **STUDENT DATABASE MANAGEMENT SYSTEM USING MYSQL**

## **1. Introduction**

A Student Database Management System is used to store, organize, and manage student academic records efficiently. In educational institutions, managing student marks manually can be difficult and time-consuming. This project uses **MySQL**, a relational database management system, to store student data and perform various operations such as data retrieval, analysis, and ranking.

The project demonstrates the use of SQL queries in MySQL to create tables, insert records, calculate total marks and percentages, and analyze student performance.

---

## **2. Objective**

The objectives of this project are:

* To design a student database using **MySQL**.
* To perform data operations such as **insert, update, and retrieve student records**.
* To analyze student performance using **SQL queries and functions**.

---

## **3. Tools and Technologies**

| Tool                           | Purpose                    |
| ------------------------------ | -------------------------- |
| MySQL                          | Database Management System |
| SQL                            | Query Language             |
| MySQL Workbench / Command Line | Database Interface         |

---

## **4. Database Design**

### **Database Name**

`student`

### **Table 1: student2**

| Column Name  | Data Type   | Description                 |
| ------------ | ----------- | --------------------------- |
| student_id   | VARCHAR(10) | Unique ID of student        |
| student_name | CHAR(20)    | Name of the student         |
| tamil        | INT         | Tamil subject marks         |
| english      | INT         | English subject marks       |
| maths        | INT         | Mathematics marks           |
| total_mark   | INT         | Total marks of all subjects |
| percentage   | INT         | Average percentage          |

---

### **Table 2: classroom**

| Column Name | Data Type   | Description        |
| ----------- | ----------- | ------------------ |
| student_id  | VARCHAR(10) | Student ID         |
| age         | INT         | Age of the student |

---

## **5. Implementation**

### **1. Database Creation**

The database was created using the MySQL command:

```sql
CREATE DATABASE student;
```

---

### **2. Table Creation**

Tables were created to store student details and classroom information.

Example:

```sql
CREATE TABLE student2(
student_id VARCHAR(10) PRIMARY KEY,
student_name CHAR(20) NOT NULL,
tamil INT,
english INT,
maths INT
);
```

---

### **3. Data Insertion**

Student records were inserted using the **INSERT INTO** command.

Example:

```sql
INSERT INTO student2
(student_id,student_name,tamil,english,maths)
VALUES
("A001","aakash",70,80,90),
("A002","abishek",79,89,89),
("A003","bharath",89,45,67);
```

---

### **4. Data Modification**

New columns such as **total_mark** and **percentage** were added using **ALTER TABLE** and calculated using **UPDATE queries**.

Example:

```sql
UPDATE student2
SET total_mark = tamil + english + maths;
```

---

### **5. Data Retrieval**

Different queries were used to retrieve student information based on conditions.

Examples include:

* Students with marks greater than a specific value
* Students with percentage below a certain level
* Students whose names start with a particular letter

Example query:

```sql
SELECT * FROM student2 WHERE percentage < 80;
```

---

### **6. SQL Operations Used**

The project demonstrates multiple SQL operations such as:

**Filtering**

* WHERE clause
* AND / OR / NOT operators

**Pattern Searching**

* LIKE operator

Example:

```sql
SELECT * FROM student2 WHERE student_name LIKE 'A%';
```

---

### **7. Aggregate Functions**

Aggregate functions were used to analyze marks.

Functions used:

* `SUM()` – Total marks
* `AVG()` – Average marks
* `MAX()` – Highest marks
* `MIN()` – Lowest marks
* `COUNT()` – Number of records

Example:

```sql
SELECT AVG(tamil) FROM student2;
```

---

### **8. Joins**

Joins were used to combine data from **student2** and **classroom** tables.

Types of joins used:

* Inner Join
* Left Join
* Right Join

Example:

```sql
SELECT student2.student_id, student_name, classroom.age
FROM student2
INNER JOIN classroom
ON student2.student_id = classroom.student_id;
```

---

### **9. Subqueries**

Subqueries were used to compare student marks with the average marks.

Example:

```sql
SELECT student_name,tamil
FROM student2
WHERE tamil > (SELECT AVG(tamil) FROM student2);
```

---

### **10. Window Functions**

Window functions were used to rank students based on their total marks.

Functions used:

* RANK()
* DENSE_RANK()
* ROW_NUMBER()

Example:

```sql
SELECT student_id,student_name,total_mark,
RANK() OVER (ORDER BY total_mark DESC) AS rank_no
FROM student2;
```

---

## **6. Results**

The MySQL database successfully performs:

* Student data storage
* Marks calculation
* Data filtering and searching
* Performance comparison
* Student ranking

This demonstrates how MySQL can be used to manage academic records efficiently.

---

## **7. Conclusion**

This project demonstrates the use of **MySQL for managing and analyzing student data**. Through various SQL queries, the system performs operations such as data insertion, updates, filtering, joins, and ranking. The project helps in understanding how relational databases can be used to manage structured data effectively in educational institutions.

---


