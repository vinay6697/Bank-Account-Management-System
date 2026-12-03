# Bank Account Management System

## Overview

Bank Account Management System is a Java-based application developed using JDBC and PostgreSQL to manage bank accounts and perform basic banking operations.

The application allows users to create bank accounts, manage account balances, deposit money, retrieve account information and perform search operations. Account information is stored and managed in a PostgreSQL database using JDBC.

## Features

- Create a new bank account.
- Store account holder information.
- Deposit money into an existing bank account.
- Update account balance.
- Retrieve the current account balance.
- Search for bank account details.
- Store and retrieve account information from the database.

## Technologies Used

| Technology | Purpose |
|---|---|
| Java | Application development and business logic |
| JDBC | Database connectivity |
| PostgreSQL | Database management |
| SQL | Database operations |
| Maven | Dependency management |
| Eclipse IDE | Application development |
| Git and GitHub | Version control |

## Database Configuration

The application uses PostgreSQL to store and manage bank account information.

Before running the application:

1. Install PostgreSQL on your system.
2. Create a database for the application.
3. Create the required database tables according to the model classes and SQL queries used in the project.
4. Configure the database URL, username and password in the JDBC connection code.
5. Ensure that the PostgreSQL server is running.

The PostgreSQL JDBC driver is configured in the `pom.xml` file through Maven.

## How to Run the Project

1. Clone the repository using the following command:

   `git clone https://github.com/vinay6697/Bank-Account-Management-System.git`

2. Open Eclipse IDE or any Java-supported IDE.
3. Import the project as an existing Maven project.
4. Allow Maven to download the required dependencies.
5. Configure the PostgreSQL database and create the required tables.
6. Update the database connection details.
7. Run the main Java class.
8. Perform the available banking operations.

## Concepts Used

- Core Java
- Object-Oriented Programming
- JDBC Connectivity
- Relational Database Management
- SQL Queries
- Database CRUD Operations
- Maven Dependency Management

## Future Enhancements

- Money transfer between bank accounts.
- Transaction history management.
- Account holder authentication.
- Improved input validation and exception handling.
- Graphical user interface.
- REST API integration using Spring Boot.

## Author

**Vinay**

GitHub: [vinay6697](https://github.com/vinay6697)
