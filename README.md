<h1>What is COUNT in DBMS?</h1> 

👉 COUNT is an aggregate function used to count the number of records (rows) in a table.

It tells us how many rows are present.

SELECT COUNT(column_name)
FROM table_name;
✅ COUNT with WHERE clause

👉 Used when you want to count records that satisfy a condition.

🔹 Syntax
SELECT COUNT(*)
FROM table_name
WHERE condition;

🔹 Example

Table: student

id	name	age
1	A	18
2	B	20
3	C	18
Query:
SELECT COUNT(*)
FROM student
WHERE age = 18;

Output:
2
----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
1️⃣ COUNT(*)
SELECT COUNT(*) FROM table_name;


Counts all rows in the table, regardless of NULLs.

It doesn’t care about columns—every row is counted as 1.

Example:

id	name	age
1	Alice	23
2	Bob	NULL
3	Carol	25
SELECT COUNT(*) FROM table_name;


Result: 3 ✅ (counts all 3 rows)

2️⃣ COUNT(column_name)
SELECT COUNT(age) FROM table_name;


Counts only non-NULL values in that column.

Ignores other columns.

Using the same table:

SELECT COUNT(age) FROM table_name;


Result: 2 ✅ (counts only 23 and 25, ignores NULL)

3️⃣ Important Notes

If your table has other columns (like name, phone, id) it does not matter for COUNT(column_name).

Only COUNT(*) counts all rows, and COUNT(column_name) counts only non-NULL values in that column.
