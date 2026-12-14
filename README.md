# Week 2 Assignment: Introduction to SQL

This repository contains the solutions for the Week 2 SQL assignment using the `sales` database.

## Topics covered

- Selecting specific columns with `SELECT`
- Filtering records with `WHERE`
- Sorting results with `ORDER BY`
- Limiting results with `LIMIT`
- Retrieving all columns and records with `SELECT *`

## Files

- `answer.sql` — SQL queries for all five assignment questions.

## How to run

1. Make sure the `sales` database has been imported into your MySQL server.
2. Open MySQL Workbench or your MySQL terminal.
3. Select the database:

   ```sql
   USE sales;
   ```

4. Open and execute the queries in `answer.sql`.

## Assignment questions

1. Retrieve payment check number, payment date, and amount.
2. Retrieve orders with status `In Process`, sorted by order date in descending order.
3. Retrieve Sales Representatives, sorted by employee number in descending order.
4. Retrieve every column and record from the offices table.
5. Retrieve the five products with the lowest buy prices.
