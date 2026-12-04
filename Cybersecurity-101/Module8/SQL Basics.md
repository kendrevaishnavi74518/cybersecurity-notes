### Different Types of Databases
- The two primary types: relational databases (SQL) vs non-relational databases (NoSQL). 
1. Relational databases: Stores structured data, meaning the data inserted into this database follows a structure. For example, the data collected on a user consists of first_name, last_name, email_address, username and password. When a new user joins, an entry is made in the database following this structure. This structured data is stored in rows and columns in a table, relationships can then be made between two or more tables (for example, user and order_history), hence the term relational databases. **Relational databases are often used when the data being stored is reliably going to be received in a consistent format, where accuracy is important, such as when processing e-commerce transactions.**
2. Non-relational databases:It stores data in a non-tabular format. For example, if documents are being scanned, which can contain varying types and quantities of data, and are stored in a database that calls for a non-tabular format. Non-relational databases, on the other hand, are better used when the data being received can vary greatly in its format but need to be collected and organised in the same place, such as social media platforms collecting user-generated content.

### Tables, Rows and Columns

| Term | Meaning | Example |
| --- | --- | --- |
| **Table** | A collection of related records organized into rows and columns. | `Books` |
| **Column** | A field that represents one attribute and has a defined data type. Common types include strings, integers, decimals, dates, and times. | `id`, `Name`, `Published_date` |
| **Row** | A single record containing values for the table’s columns. | `1`, `Android Security Internals`, `2014-10-14` |

### Primary and Foreign Keys

| Key | Meaning | Example |
| --- | --- | --- |
| **Primary Key** | A column or combination of columns that uniquely identifies each row. A table can have only one primary key. | `Books.id` uniquely identifies each book. |
| **Foreign Key** | A column or combination of columns that references a key in another table, linking related records. A table can have multiple foreign keys. | `Books.author_id` references `Authors.id`. |

### SQL & Its Benefits
- SQL (Structured Query Language)is a programming language that can be used to query, define and manipulate the data stored in a relational database. 

- The Benefits of SQL and Relational Databases: 
    1. Fast: Relational databases, the kind SQL is designed for, can return massive amounts of data almost instantly thanks to indexing and optimized query processing.
    2. Easy to learn: Unlike many programming languages, SQL uses English-like syntax, which makes it much easier to pick up. Its readability lets users focus on learning its functions and structure.
    3. Reliable: Relational databases help ensure data accuracy by enforcing a strict structure that data must fit before it can be inserted.
    4. Flexible: SQL offers a wide range of querying capabilities, allowing users to perform large-scale data analysis efficiently.

### Database Statements

| MySQL command | Purpose |
| --- | --- |
| `CREATE DATABASE database_name;` | Creates a new database. |
| `SHOW DATABASES;` | Lists available databases. |
| `USE database_name;` | Selects the database for subsequent statements. |
| `DROP DATABASE database_name;` | Deletes the database and all its tables. |

## Table Statements
1. CREATE TABLE
Creates a table in the selected database. Define each column’s name, data type, and any constraints.
```sql
CREATE TABLE book_inventory (
    book_id INT AUTO_INCREMENT PRIMARY KEY,
    book_name VARCHAR(255) NOT NULL,
    publication_date DATE
);
```
- `INT AUTO_INCREMENT PRIMARY KEY` automatically generates an integer ID that uniquely identifies each book.
- `VARCHAR(255) NOT NULL` allows up to 255 characters and disallows `NULL`.
- `DATE` stores a calendar date.

### Other Table Commands

| MySQL command | Purpose |
| --- | --- |
| `SHOW TABLES;` | Lists tables in the selected database. |
| `DESCRIBE book_inventory;` | Shows column names, data types, nullability, keys, and defaults. `DESC` is shorthand for `DESCRIBE`. |
| `ALTER TABLE book_inventory ADD page_count INT;` | Adds an integer column. `ALTER TABLE` can also rename columns, change data types, or remove columns. |
| `DROP TABLE table_name;` | Deletes the table and all its rows. |

### CRUD
- **CRUD** stands for **Create**, **Read**, **Update**, and **Delete**. These operations manage records in a table.
1. Create (`INSERT INTO`)- Adds a new row. 
```sql
INSERT INTO books (id, name, published_date, description)
VALUES (1, 'Android Security Internals', '2014-10-14',
        'An In-Depth Guide to Android''s Security Architecture');
```
2. Read (`SELECT`)

| MySQL command | Purpose |
| --- | --- |
| `SELECT * FROM books;` | Retrieves all columns. |
| `SELECT name, description FROM books;` | Retrieves only the listed columns. |

3. Update (`UPDATE`)- `SET` specifies the new value. `WHERE` selects the rows to update.
```sql
UPDATE books
SET description = 'An In-Depth Guide to Android''s Security Architecture.'
WHERE id = 1;
```
4. Delete (`DELETE`)- Removes rows that match the `WHERE` condition.
```sql
DELETE FROM books WHERE id = 1;
```

### SQL Clauses
- A **clause** is part of an SQL statement that specifies how to retrieve, filter, group, or sort data. `FROM` specifies the table, and `WHERE` filters individual rows before grouping.

| Clause | Result |
| --- | --- |
|  `SELECT DISTINCT name FROM books;` | Returns each book title once, even if it appears in multiple rows. |
|  `SELECT name, COUNT(*) FROM books GROUP BY name;` | Groups rows by title and counts the rows in each group. `Ethical Hacking` has a count of `2`. |
| `SELECT * FROM books ORDER BY published_date ASC;` | Sorts books from oldest to newest publication date. |
| `SELECT * FROM books ORDER BY published_date DESC;` | Sorts books from newest to oldest publication date. |
| `SELECT name, COUNT(*) FROM books GROUP BY name HAVING name LIKE '%Hack%';` | Filters groups after grouping, keeping titles that contain `Hack` and showing their counts. |

### SQL Operators
- Operators in a `WHERE` clause help filter which rows a query returns.
- Logical and Filtering Operators: 

| Operator | MySQL command | Result |
| --- | --- | --- |
| `LIKE` | `SELECT * FROM books WHERE description LIKE '%guide%';` | Finds descriptions containing `guide`. `%` matches zero or more characters. |
| `AND` | `SELECT * FROM books WHERE category = 'Offensive Security' AND name = 'Bug Bounty Bootcamp';` | Returns rows that satisfy both conditions. |
| `OR` | `SELECT * FROM books WHERE name LIKE '%Android%' OR name LIKE '%iOS%';` | Returns rows whose title contains `Android`, `iOS`, or both. |
| `NOT` | `SELECT * FROM books WHERE NOT description LIKE '%guide%';` | Reverses the condition and returns descriptions that do not contain `guide`. |
| `BETWEEN` | `SELECT * FROM books WHERE id BETWEEN 2 AND 4;` | Returns IDs from `2` through `4`, including both endpoints. |

### Comparison Operators

| Operator | MySQL command | Result |
| --- | --- | --- |
| `=` | `SELECT * FROM books WHERE name = 'Designing Secure Software';` | Finds books with the specified title. |
| `!=` | `SELECT * FROM books WHERE category != 'Offensive Security';` | Finds books whose category differs from `Offensive Security`. |
| `<` | `SELECT * FROM books WHERE published_date < '2020-01-01';` | Finds books published before the given date. |
| `>` | `SELECT * FROM books WHERE published_date > '2020-01-01';` | Finds books published after the given date. |
| `<=` | `SELECT * FROM books WHERE published_date <= '2021-11-15';` | Finds books published on or before the given date. |
| `>=` | `SELECT * FROM books WHERE published_date >= '2021-11-02';` | Finds books published on or after the given date. |

## String Functions
- String functions combine text or extract information from it.

| Function | MySQL command | Result |
| --- | --- | --- |
| `CONCAT()` | `SELECT CONCAT(name, ' is a type of ', category, ' book.') AS book_info FROM books;` | Combines the title, category, and fixed text into one string per row. |
| `GROUP_CONCAT()` | `SELECT category, GROUP_CONCAT(name SEPARATOR ', ') AS books FROM books GROUP BY category;` | Combines book titles from multiple rows into one comma-separated string per category. |
| `SUBSTRING()` | `SELECT SUBSTRING(published_date, 1, 4) AS published_year FROM books;` | Extracts four characters starting at position `1`, giving the publication year. |
| `LENGTH()` | `SELECT LENGTH(name) AS name_length FROM books;` | Returns the length of each title in bytes. Use `CHAR_LENGTH(name)` to count characters. |

## Aggregate Functions
- Aggregate functions summarize multiple rows into one result per group or one result for the whole query.

| Function | MySQL command | Result |
| --- | --- | --- |
| `COUNT()` | `SELECT COUNT(*) AS total_books FROM books;` | Counts all rows in `books`. |
| `SUM()` | `SELECT SUM(price) AS total_price FROM books;` | Adds all non-`NULL` prices. |
| `MAX()` | `SELECT MAX(published_date) AS latest_book FROM books;` | Returns the latest publication date. |
| `MIN()` | `SELECT MIN(published_date) AS earliest_book FROM books;` | Returns the earliest publication date. |