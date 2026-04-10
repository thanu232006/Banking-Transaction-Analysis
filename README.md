# 🏦 Banking Transaction Analysis (SQL Project)

## 📌 Project Overview

This project implements a **Basic Banking Database System** using **MySQL**.
It manages **customer information** and **transaction records**, while demonstrating **core SQL concepts** used in real-world database systems.

The project includes:

* Customer Management
* Transaction Tracking
* Financial Analysis Queries
* SQL Joins & Window Functions
* Subqueries & Aggregation

---

# 🗄️ Database Setup

## Create Database

```sql
CREATE DATABASE bank_system;
USE bank_system;
```

This database stores all tables related to the banking system.

---

# 📋 Tables Used

## 1️⃣ Customers Table

Stores basic information about bank customers.

| Column   | Description                                      |
| -------- | ------------------------------------------------ |
| cus_id   | Unique customer ID (Primary Key, Auto Increment) |
| name     | Customer name                                    |
| email    | Customer email                                   |
| city     | Customer city                                    |
| acc_type | Account type (Savings / Current)                 |
| acc_bal  | Current account balance                          |

### 🎯 Purpose

Maintains customer account details.

---

## 2️⃣ Transactions Table

Stores financial transactions performed by customers.

| Column   | Description                                           |
| -------- | ----------------------------------------------------- |
| tra_id   | Unique transaction ID                                 |
| cus_id   | Customer ID (Foreign Key referencing customers table) |
| amount   | Transaction amount                                    |
| tra_type | Transaction type (Credit / Debit)                     |
| tra_mode | Mode of transaction (UPI, ATM, NEFT, IMPS)            |
| tra_date | Date and time of transaction                          |

### 🎯 Purpose

Records deposits, withdrawals, and other transaction activities.

---

# 📥 Sample Data

Customers belong to cities such as:

* Hyderabad
* Delhi
* Mumbai
* Chennai
* Bangalore

Transactions are performed using modes like:

* UPI
* ATM
* NEFT
* IMPS

---

# 🔍 SQL Queries

## 1. View All Customers

```sql
SELECT * FROM customers;
```

Displays all customer records stored in the database.

---

## 2. View All Transactions

```sql
SELECT * FROM transactions;
```

Displays all transaction records in the system.

---

## 3. Customers With Balance Greater Than 1500

```sql
SELECT cus_id, name 
FROM customers 
WHERE acc_bal > 1500;
```

Retrieves customers whose account balance is greater than 1500.

---

## 4. Sort Transactions by Date

```sql
SELECT * 
FROM transactions 
ORDER BY tra_date DESC;
```

Displays transactions sorted from latest to oldest.

---

## 5. Show Unique Transaction Modes

```sql
SELECT DISTINCT tra_mode 
FROM transactions;
```

Example Output:

* UPI
* ATM
* NEFT
* IMPS

---

## 6. Top 5 Transactions by Amount

```sql
SELECT * 
FROM transactions 
ORDER BY amount DESC 
LIMIT 5;
```

Retrieves the five largest transactions.

---

## 7. Customers Whose Name Starts With 'A'

```sql
SELECT * 
FROM customers 
WHERE name LIKE 'A%';
```

Example:

* Alice
* Anjali
* Arjun

---

## 8. Total Transaction Amount Per Customer

```sql
SELECT cus_id, SUM(amount) 
FROM transactions 
GROUP BY cus_id;
```

Calculates total transaction amount for each customer.

---

## 9. Customers With Total Transactions Greater Than 2000

```sql
SELECT cus_id, SUM(amount)
FROM transactions
GROUP BY cus_id
HAVING SUM(amount) > 2000;
```

**Note:**
`HAVING` is used because filtering happens **after aggregation**.

---

## 10. Join Customers and Transactions

```sql
SELECT c.name, t.amount, t.tra_type
FROM customers c
JOIN transactions t 
ON c.cus_id = t.cus_id;
```

Displays:

* Customer Name
* Transaction Amount
* Transaction Type

---

## 11. Running Total of Transactions

```sql
SELECT cus_id, amount,
SUM(amount) OVER(
PARTITION BY cus_id 
ORDER BY tra_date
) AS running_total
FROM transactions;
```

### Concept Used

* Window Functions

---

## 12. Rank Customers by Account Balance

```sql
SELECT name, acc_bal,
DENSE_RANK() OVER(
ORDER BY acc_bal DESC
) AS rank_no
FROM customers;
```

### Concept Used

* Ranking Function (DENSE_RANK)

---

## 13. Customers With Above-Average Transactions

```sql
SELECT cus_id
FROM transactions
GROUP BY cus_id
HAVING AVG(amount) >
(
SELECT AVG(amount) 
FROM transactions
);
```

### Concepts Used

* Subqueries
* Aggregation

---

# 🧠 SQL Concepts Demonstrated

This project demonstrates:

* Database Creation
* Table Creation
* Primary Keys
* Foreign Keys
* Data Insertion
* WHERE Filtering
* ORDER BY Sorting
* DISTINCT Values
* Aggregation (SUM, AVG)
* GROUP BY
* HAVING Clause
* Table Joins
* Window Functions
* Ranking Functions
* Subqueries

---

# ✅ Conclusion

This project simulates a **Basic Banking System Database** and demonstrates how SQL can be used to:

✔ Manage customer records
✔ Track transaction activities
✔ Perform financial analysis
✔ Generate business insights

This project provides a **strong foundation for SQL database design and real-world query usage**.

---

