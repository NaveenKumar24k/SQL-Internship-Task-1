# Library Management System Database

## Project Overview
This project involves the design and setup of a relational database schema for a **Library Management System**. The goal was to create a structured database that effectively manages books, authors, library members, and borrowing transactions.

## Domain Description
The system is designed to handle the following core entities:
* **Authors:** Stores details about book authors (Name, Country).
* **Books:** Manages the book collection, linked to authors via Foreign Keys.
* **Members:** Stores user information for those who join the library.
* **Borrowing Records:** A transaction table that tracks which member borrowed which book and when.

## Files in this Repository
* `library_schema.sql`: The SQL script used to create the database, define tables, and set up Primary/Foreign Key constraints.
* `ER_Diagram.png`: An Entity-Relationship diagram visualizing the schema structure and relationships.

## Tools Used
* **Database Engine:** MySQL
* **Design Tool:** dbdiagram.io / MySQL Workbench
