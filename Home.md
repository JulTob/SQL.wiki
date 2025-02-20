# 🅂🅀🄻

SQL is a standard language for storing, manipulating and retrieving data in databases.

SQL stands for **Structured Query Language**.

It’s a declarative language. It also contains procedural elements.

ANSI/ISO standard since 1986\.

Every table is broken up into smaller entities called fields. A field is a column in a table that is designed to maintain specific information about every record in the table.

A record, also called a row, is each individual entry that exists in a table. A record is a horizontal entity in a table.

A column is a vertical entity in a table that contains all information associated with a specific field in a table.

The SQL language is subdivided into several language elements, including:

* Clauses, which are constituent components of statements and queries. (In some cases, these are optional.)[\[19\]](https://en.wikipedia.org/wiki/SQL#cite_note-ANSI/ISO/IEC-22)

* Expressions, which can produce either [scalar](https://en.wikipedia.org/wiki/Scalar_\(computing\)) values, or [tables](https://en.wikipedia.org/wiki/Table_\(database\)) consisting of [columns](https://en.wikipedia.org/wiki/Column_\(database\)) and [rows](https://en.wikipedia.org/wiki/Row_\(database\)) of data

* Predicates, which specify conditions that can be evaluated to SQL [three-valued logic (3VL)](https://en.wikipedia.org/wiki/Ternary_logic) (true/false/unknown) or [Boolean](https://en.wikipedia.org/wiki/Boolean_logic) [truth values](https://en.wikipedia.org/wiki/Truth_value) and are used to limit the effects of statements and queries, or to change program flow.

* Queries, which retrieve the data based on specific criteria. This is an important element of SQL.

* Statements, which may have a persistent effect on schemata and data, or may control [transactions](https://en.wikipedia.org/wiki/Database_transaction), program flow, connections, sessions, or diagnostics.

  * SQL statements also include the [semicolon](https://en.wikipedia.org/wiki/Semicolon) (";") statement terminator. Though not required on every platform, it is defined as a standard part of the SQL grammar.

* [Insignificant whitespace](https://en.wikipedia.org/wiki/Whitespace_\(computer_science\)) is generally ignored in SQL statements and queries, making it easier to format SQL code for readability.

# 

# What Can SQL do?

* SQL can execute queries against a database  
* SQL can retrieve data from a database  
* SQL can insert records in a database  
* SQL can update records in a database  
* SQL can delete records from a database  
* SQL can create new databases  
* SQL can create new tables in a database  
* SQL can create stored procedures in a database  
* SQL can create views in a database  
* SQL can set permissions on tables, procedures, and views

# 

# Using SQL in Your Web Site

To build a website that shows data from a database, you will need:

* An RDBMS database program (i.e. MS Access, SQL Server, MySQL)  
* To use a server-side scripting language. Like PHP or ASP.  
* To use SQL to get the data you want.  
* To use HTML / CSS to style the page.

## RDBMS

RDBMS stands for Relational Database Management System.

RDBMS is the basis for SQL, and for all modern database systems such as MS SQL Server, IBM DB2, Oracle, MySQL, and Microsoft Access.

The data in RDBMS is stored in database objects called tables. A table is a collection of related data entries and it consists of columns and rows.

# 

# Database Tables

A database most often contains one or more tables. Each table is identified by a name (e.g. "Customers" or "Orders"). Tables contain records (rows) with data.

In this tutorial we will use the well-known Northwind sample database (included in MS Access and MS SQL Server).

# Commands

* SQL keywords are NOT case sensitive: select is the same as SELECT  
* Some database systems require a semicolon at the end of each SQL statement.  
* Semicolon is the standard way to separate each SQL statement in database systems that allow more than one SQL statement to be executed in the same call to the server.

The most important commands

* **SELECT** \- extracts data from a database  
* **UPDATE** \- updates data in a database  
* **DELETE** \- deletes data from a database  
* **INSERT INTO** \- inserts new data into a database  
* **CREATE DATABASE** \- creates a new database  
* **ALTER DATABASE** \- modifies a database  
* **CREATE TABLE** \- creates a new table  
* **ALTER TABLE** \- modifies a table  
* **DROP TABLE** \- deletes a table  
* **CREATE INDEX** \- creates an index (search key)  
* **DROP INDEX** \- deletes an index


