 Bookstore Inventory Management System
Project Description
This project models a simple Bookstore Inventory Management System using PostgreSQL.
It stores:
- Books available in the bookstore
- Customers who purchase books
- Orders placed by customers
 SQL Files Explanation
1️. create_tables.sql
Contains all Data Definition Language (DDL) statements.
It creates:
- Books table
- Customers table
- Orders table
2️. insert_data.sql
Contains Data Manipulation Language (DML) INSERT statements.
It inserts at least 5 records into each table.
3️. manipulate_data.sql
Contains:
- UPDATE statements (modify book price and stock)
- DELETE statements (remove customer and order)
- SELECT queries (retrieve filtered data)
Assumptions
- Primary keys are manually inserted integers (no SERIAL used).
- Email is unique for each customer.
- No foreign key relationships were defined as instructed.
- stock_quantity defaults to 0.
