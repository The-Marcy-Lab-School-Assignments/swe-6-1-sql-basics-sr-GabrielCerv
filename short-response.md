# Short Response: SQL Basics

Answer each question below. Write in complete sentences (3–5 per answer).

---

## Question 1

What is a database? Why do we use one instead of storing data in a JavaScript array on your server?

**Your answer:**

--- A database is a structured system that stores, organizes, and retrieves data straight from your application. Its manages normally by using a DBMS(Database Management System). This helps store the data for your application on a disk to ensure that your can update, edit or delete without crashes in your code being store on RAM memory that automatically disappears when the server is restarted. 

## Question 2

What is a primary key? Why does every table need one?

**Your answer:**

--- A primary key is a unique identification that is given to a column in a row. It helps to give independence to each row especially when reading data you would want to see all of the data from one person in the same row. A primary key is necessary in every table because it ensures that you can store data securely and in order, making readability easy for your user.

## Question 3

In one sentence, describe what this query does in plain English:

```sql
SELECT * FROM books WHERE genre = 'fiction' ORDER BY year DESC LIMIT 5;
```

Aim for something like: *"It returns the 5 most recently published fiction books."*

**Your answer:**

--- This query returns the 5 most recent 'fiction' published books from the books table.

## Question 4

Why is it dangerous to run `DELETE FROM books` without a `WHERE` clause? What does it actually do?

**Your answer:**

--- If you run `DELETE FROM books` you are deleting all of the rows of information in that whole books object table. The `WHERE` clause is needed in that to ensure you are only deleting a singular row of information with a specified id(with number). `WHERE` sends directions to what directly needs to be deleted.

## Question 5

What is the difference between `ORDER BY` and `LIMIT`? Could you use one without the other? Give an example to support your answer.

**Your answer:**

--- `LIMIT` is used to specify where to cut the table of data at. `ORDER BY` is used to order a table by alphabetical order either descending or ascending order. Using both together ensures that your able to order something least to most and how many by using both together. Both can be used individually for different tasks. If you want to reorder something in a table from least to greatest you would use `ORDER BY` to achieve that goal. If you wanted to just list out 5 rows from a whole table you would use `LIMIT` to do that for you.
