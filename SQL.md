# SQL, Structured Query Language

### What is SQL?
* Provides storage for apps.
* Examples of SQL databases: SQLite, MySQL, Postgres, Oracle and Microsoft SQL Server.

### What is a Relational Database?
A relational database represents a collection of related (two-dimensional) tables. Each of the tables are similar to an Excel spreadsheet, with a fixed number of named columns (the attributes or properties of the table) and any number of rows of data.

### How do I retrieve data from a SQL database?
* Write SELECT statements aka queries ------> SELECT (column) FROM (Tablename);
* The query declares what data we are looking for, where to find it in the database, and optionally, how to transform it before it is returned.

### How do I select data based on constraints?
```
SELECT column, another_column, …
FROM mytable
WHERE condition
    AND/OR another_condition
    AND/OR …;
```

***

```
Operator                          Condition                                           SQL Example
=, !=, < <=, >, >=	Standard numerical operators	                        col_name != 4
BETWEEN … AND …	        Number is within range of two values (inclusive)	col_name BETWEEN 1.5 AND 10.5
NOT BETWEEN … AND …	Number is not within range of two values (inclusive)	col_name NOT BETWEEN 1 AND 10
IN (…)	                Number exists in a list	                                col_name IN (2, 4, 6)
NOT IN (…)	        Number does not exist in a list	                        col_name NOT IN (1, 3, 5)
```

***
```
Operator	                      Condition	                     Example
=	        Case sensitive exact string comparison (notice the single equals)	col_name = "abc"

!= or <>	Case sensitive exact string inequality comparison	col_name != "abcd"

LIKE	        Case insensitive exact string comparison	col_name LIKE "ABC"

NOT LIKE	Case insensitive exact string inequality comparison	col_name NOT LIKE "ABCD"

%               Used anywhere in a string to match a sequence of zero or more characters (only with LIKE or NOT 
                LIKE)	                    col_name LIKE "%AT%"    (matches "AT", "ATTIC", "CAT" or even "BATS")

_               Used anywhere in a string to match a single character (only with LIKE or NOT LIKE)	                   
                                                               col_name LIKE "AN_"   (matches "AND", but not "AN")

IN (…)	        String exists in a list	col_name IN ("A", "B", "C")

NOT IN (…)	String does not exist in a list	col_name NOT IN ("D", "E", "F")

        Example: SELECT title, director FROM movies WHERE title LIKE "Toy Story%";
```

***

### How do I get my results alphabetized? 
* ORDER BY
```
Select query with ordered results
SELECT column, another_column, …
FROM mytable
WHERE condition(s)
ORDER BY column ASC/DESC;
```

### How do I delete duplicate rows?
* DISTINCT keyword will blindly remove duplicate row

### What is LIMIT and OFFSET?
* The LIMIT will reduce the number of rows to return, and the optional OFFSET will specify where to begin counting the number rows from.

EXAMPLE: 
```
SELECT title, year 
FROM movies
ORDER BY year DESC
LIMIT 4;
```

***

###### Resources
* https://sqlbolt.com/ lessons 1-4, 13-18



***

***

# SQL, CACHE INVALIDATION
### Normalization
* Storing data across multiple tables
* _Primary Key_: unique key that identifies a single entity. Used to join data in separate tables.
* JOIN and INNER JOIN are synonyms

```
Select query with INNER JOIN on multiple tables
SELECT column, another_table_column, …
FROM mytable
INNER JOIN another_table 
    ON mytable.id = another_table.id
WHERE condition(s)
ORDER BY column, … ASC/DESC
LIMIT num_limit OFFSET num_offset;
```

ANOTHER EXAMPLE:

```
SELECT title, domestic_sales, international_sales
FROM movies
  JOIN boxoffice
    ON movies.id = boxoffice.movie_id
WHERE international_sales > domestic_sales;
```

ANOTHER EXAMPLE:

```
SELECT title, rating
FROM movies
  JOIN boxoffice
    ON movies.id = boxoffice.movie_id
ORDER BY rating DESC;
```

***

### What is LEFT JOIN, RIGHT JOIN or FULL JOIN?
* You use these when you have asymmetric data.

***

###### Resources
* https://sqlbolt.com/ lessons 6-7
