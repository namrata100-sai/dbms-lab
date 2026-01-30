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

if dont use as here then the what is the output 

Ah! Good question. Let’s clarify carefully.

If you don’t use AS in:

SELECT COUNT(m.match_id) AS no_of_matches


and write:

SELECT COUNT(m.match_id)

1️⃣ What happens?

SQL will still compute the count correctly.

But the column name in the output will not be no_of_matches.

It will usually show as something like:

COUNT(m.match_id)
2

The exact default name can vary slightly depending on the database (MySQL, SQL Server, PostgreSQL), but generally it uses the expression itself as the column name.

2️⃣ Why use AS then?

Makes the output readable and meaningful.

Especially helpful if you are using the result in reports, or joining it with another query.

Example:

SELECT COUNT(m.match_id)
FROM matches m;


Output:

COUNT(m.match_id)
5
SELECT COUNT(m.match_id) AS no_of_matches
FROM matches m;


Output:

no_of_matches
5

✅ Cleaner and easier to understand.
