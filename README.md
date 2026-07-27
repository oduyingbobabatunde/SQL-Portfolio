# A1 Bank Management System Database

## 📌 Project Overview
This repository contains the complete relational database setup for the **A1 Bank Management System** built using **Microsoft SQL Server**. The database is designed to model core banking operations, including customer profile management, account tracking, and transaction history.

---

## 🗄️ Database Architecture & Schema

The system consists of three core relational tables designed with data integrity rules, primary keys, foreign keys, and constraints:

### 1. `A1Customer`
Stores personal and contact details for bank clients.
* **`CustomerID`** *(INT, Primary Key)*: Unique identifier for each customer.
* **`CustomerName`** *(VARCHAR(100))*: Full name of the customer.
* **`Email`** *(VARCHAR(100), Unique)*: Unique email address for notifications and logins.
* **`PhoneNumber`** *(VARCHAR(20))*: Contact phone number.
* **`City`** *(VARCHAR(50))*: Residence city.
* **`DateOfBirth`** *(DATE)*: Date of birth.

### 2. `A1Account`
Tracks accounts owned by bank customers.
* **`AccountNumber`** *(INT, Primary Key)*: Unique account number.
* **`CustomerID`** *(INT, Foreign Key)*: Links to `A1Customer(CustomerID)`.
* **`Balance`** *(DECIMAL(10, 2))*: Current available balance *(Constraint: Must be $\ge 0$)*.
* **`AccountType`** *(VARCHAR(50))*: Specifies account type *(Constraint: Allowed values are `'Savings'` or `'Checking'`)*.

### 3. `A1Transaction`
Records all financial activities across accounts.
* **`TransactionID`** *(INT, Primary Key)*: Unique transaction receipt ID.
* **`AccountNumber`** *(INT, Foreign Key)*: Links to `A1Account(AccountNumber)`.
* **`TransactionType`** *(VARCHAR(20))*: Type of movement *(Constraint: Allowed values are `'Deposit'` or `'Withdrawal'`)*.
* **`Amount`** *(DECIMAL(10, 2))*: Monetary value of the transaction.
* **`TransactionDate`** *(DATE)*: Date the transaction took place.

---

## 🔒 Data Integrity & Constraints
* **Primary & Foreign Keys:** Enforces referential integrity so transactions map to valid accounts, and accounts map to existing customers.
* **Check Constraints:** 
  * Prevents negative account balances (`CHK_Balance`).
  * Restricts account types to **Savings** or **Checking**.
  * Restricts transaction types to **Deposit** or **Withdrawal**.
* **Unique Constraint:** Ensures every registered customer email is unique.

---

## 🛠️ How to Deploy & Use

1. Open **Microsoft SQL Server Management Studio (SSMS)**.
2. Download or copy the `A1BankManagementDB.sql` script from this repository.
3. In SSMS, click **File -> Open -> File** and select `A1BankManagementDB.sql`.
4. Click **Execute** (or press `F5`).
5. The script will automatically create the `A1BankManagement` database, build all three tables with appropriate constraints, and insert sample seed data.
