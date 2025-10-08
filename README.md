**Console Banking System (JDBC + MySQL)**
=========================================

**Project Description**
-----------------------

This is a **simple console-based banking system** implemented in **Java** using **JDBC** and **MySQL**.The system allows users to perform basic banking operations such as creating accounts, depositing and withdrawing money, transferring funds between accounts, and checking account balances.

It demonstrates **core Java programming concepts**, **database connectivity**, **input validation**, and **simple transaction management**. This project is ideal for beginners who want to learn how Java interacts with a database and how to structure a simple console application.

**Features**
------------

*   Create a new bank account with an initial deposit
    
*   Deposit money into an existing account (no negative deposits allowed)
    
*   Withdraw money from an account with balance check (no negative withdrawals allowed)
    
*   Transfer money between accounts with balance verification
    
*   Check account balance
    
*   Simple input validation for amounts and account existence
    

**Technologies Used**
---------------------

*   Java 11+
    
*   JDBC (Java Database Connectivity)
    
*   MySQL
    
*   File Handling for database connection parameters (db.properties)
    
*   Console-based user interface
    

**Database Schema**
-------------------

### **Accounts Table**

`   CREATE TABLE accounts (      account_number INT PRIMARY KEY AUTO_INCREMENT,      name VARCHAR(100) NOT NULL,      balance DOUBLE DEFAULT 0  );   `


**How to Run**
--------------

1.  git clone https://github.com//ConsoleBankingSystem.git
    
2.  Import the project into your IDE (Eclipse, IntelliJ, etc.)
    
3.  url=jdbc:mysql://localhost:3306/banking\_systemusername=rootpassword=yourpassword
    
4.  Make sure the database and accounts table exist in MySQL.
    
5.  Run BankApp.java to start the console application.
    

**Usage**
---------

1.  1\. Create Account2. Deposit3. Withdraw4. Transfer5. Show Balance6. Exit
    
2.  Enter account numbers and amounts as requested.
    
3.  The program validates input and performs the requested operation.
    
4.  Exiting the application will safely close all connections.
    

**Project Structure**
---------------------

BankingSystemSimple/

│

├── src/

│ └── BankApp.java // Main application

│

└── resources/

| └── db.properties // Database connection info

**Future Enhancements**
-----------------------

*   Add a **transactions history table** and display transaction history.
    
*   Implement **manual commit/rollback** for multi-step transactions.
    
*   Add a **GUI interface** using JavaFX or Swing.
    
*   Add **user authentication** for accounts.
    

**License**
-----------

This project is open-source and free to use.
