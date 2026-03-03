\# **Database**



\- Database is collection of data in a format that can be easily accessed (Digital)

\- A software application used to manage our DB is called DBMS (Database Management System)





\# **Types of Databases**



1. Relational- Data stored in tables.   ex, MySQL, oracle
2. Non-relational (NoSQL)- data not stored in tables.  ex, mongodb





* We use SQL to work with relational DBMS.









**What is SQL?**

 

* Structured Query Language
* SQL is a programming language used to interact with relational databases.



It is used to perform CRUD operations :

* Create
* Read
* Update
* Delete





***# Creating our First Database***

#### 

* CREATE DATABASE db\_name;
* DROP DATABASE db\_name;







*# Creating our First Table*



USE db\_name;





CREATE TABLE table\_name (

column\_name1 datatype constraint,

column\_name2 datatype constraint,

column\_name2 datatype constraint

);





CREATE TABLE student (

  id int PRIMARY KEY,

  name varchar(50),

  age int NOT NULL

   );





* *SQL Datatypes*

&nbsp;     Signed \& Unsigned





TINYINT UNSIGNED (0 to 255)

TINYINT (-128 to 127)









* *T**ypes of SQL Commands***





DDL (Data Definition Language) : create, alter, rename, truncate \& drop



DML (Data Manipulation Language) : select, insert, update \& delete



DCL (Data Control Language) : grant \& revoke permission to users

DQL (Data Query Language) : select



TCL (Transaction Control Language) : start transaction, commit, rollback etc.





* ***Database related Queries***





CREATE DATABASE db\_name;

DROP DATABASE db\_name;



CREATE DATABASE IF NOT EXISTS collage;



DROP DATABASE db\_name;

DROP DATABASE IF EXISTS db\_name;



SHOW DATABASES;

SHOW TABLES;







* ***Table related Queries***

<b>        Create</b>



CREATE TABLE table\_name (

column\_name1 datatype constraint,

column\_name2 datatype constraint,

);







* **Table related Queries**
* 
**&nbsp;      Select \& View ALL columns**



SELECT \* FROM table\_name;

SELECT \* FROM student;







* **Table related Queries - Insert**



INSERT INTO table\_name

(colname1, colname2);

VALUES

(col1\_v1, col2\_v1),

(col1\_v2, col2\_v2);





* Keys





Primary Key



* It is a column (or set of columns) in a table that uniquely identifies each row. (a unique id)
* There is only 1 PK \& it should be NOT null.







Foreign Key



* A foreign key is a column (or set of columns) in a table that refers to the primary key in another table.
* FKs can have duplicate \& null values.





\# Constraints

&nbsp;    SQL constraints are used to specify rules for data in a table.

&nbsp; 



NOT NULL- columns cannot have a null value

UNIQUE  - all values in column are different

PRIMARY KEY - makes a column unique \& not null but used only for one







\# Constraints

&nbsp;         FOREIGN KEY



* FOREIGN KEY prevent actions that would destroy links between tables
* DEFAULT sets the default value of a column





\# Constraints



CHECK - it can limit the values allowed in a column







\# Select in Detail

&nbsp;   - used to select any data from the database



. Basic Syntax

&nbsp;   SELECT col1, col2 FROM table\_name;

&nbsp; 

. To Select ALL

&nbsp;    SELECT \* FROM table\_name;





\# Where Clause

&nbsp;    To define some conditions



SELECT col1, col2 FROM table\_name

WHERE conditions;



\# Where Clause

&nbsp;    Using Operators in WHERE





1. Arithmetic Operators : +(addition), -(subtraction),    \*(multiplication), /(division), %(modulus)



2\. Comparison Operators : = (equal to), != (not equal to), > , >=

&nbsp;    , <, <=



3\. Logical Operators : AND, OR , NOT, IN, BETWEEN, ALL, LIKE, ANY



4\. Bitwise Operators : \& (Bitwise AND), | (Bitwise OR)





Operators



* AND (to check for both conditions to be true)

.  OR (to check for one of the conditions to be true)





* Between (selects for a given range)

.  In - (matches any value in the list)

.  NOT- (to negate the given condition)





\# Limit Clause



&nbsp;  - Sets an upper limit on number of (tuples)rows to be returned



SELECT col1, col2 FROM table\_name

LIMIT number;





\# Order By Clause

&nbsp;  - To sort in ascending (ASC) or descending order (DESC)



SELECT col1, col2 FROM table\_name

ORDER BY col\_name(s) ASC;





\# Aggregate Functions

&nbsp;   - Aggregare functions perform a calculation on a set of values, and return a single value.

&nbsp; 

COUNT( )

MAX( )

MIN( )

SUM( )

AVG()





\# Group By Clause

&nbsp;   - Groups rows that have the same values into summary rows.

It collects data from multiple records and groups the result by one or more column.



* \*Generally we use group by with some aggregation function.





\# Having Clause



Similar to Where i.e. applies some condition on rows.

Used when we want to apply any condition after grouping.



&nbsp;

\#  General Order



SELECT column(s)

FROM table\_name

WHERE condition

GROUP BY column(s)

HAVING condition

ORDER BY column(s) ASC;





\# Having Clause

Similar to Where i.e. applies some condition on rows.

Used when we want to apply any condition after grouping.





\# Table related Queries

&nbsp;   Update (to update existing rows)



UPDATE table\_name

SET col1 = val1, col2 = val2

WHERE condition;





\# Table related Queries

&nbsp; Delete (to delete existing rows)



DELETE FROM table\_name

WHERE condition;





**Cascading for FK**



**On Delete Cascade** 

When we create a foreign key using this option, it deletes the referencing rows in the child table

when the referenced row is deleted in the parent table which has a primary key**.**



**On Update Cascade**

When we create a foreign key using UPDATE CASCADE the referencing rows are updated in the child

table when the referenced row is updated in the parent table which has a primary key.



**# Table related Queries**

    **- Alter (to change the schema)**





* ADD Column

ALTER TABLE table\_name

ADD COLUMN column\_name datatype constraint;



* **DROP Column**

ALTER TABLE table\_name

DROP COLUMN column\_name;



* **RENAME Table**

ALTER TABLE table\_name

RENAME TO new\_table\_name;





* **CHANGE Column (rename)**

ALTER TABLE table\_name

CHANGE COLUMN old\_name new\_name new\_datatype new\_constraint;





*  **MODIFY Column (modify datatype/ constraint)**

ALTER TABLE table\_name

MODIFY col\_name new\_datatype new\_constraint;







* **Truncate (to delete table's data)**

TRUNCATE TABLE table\_name ;



*  **Joins in SQL**
* Join is used to combine rows from two or more tables, based on a related column between them.





**# Types of Joins**



1.  **Inner Join**
1. 
**&nbsp;    -** Returns records that have matching values in both tables



Syntax

SELECT column(s)

FROM tableA

INNER JOIN tableB

ON tableA.col\_name = tableB.col\_name;





**2. Left Join**

    Returns all records from the left table, and the matched records from the right table



Syntax

SELECT column(s)

FROM tableA

LEFT JOIN tableB

ON tableA.col\_name = tableB.col\_name;



**3. Right Join**

    Returns all records from the right table, and the matched records

from the left table



Syntax

SELECT column(s)

FROM tableA

RIGHT JOIN tableB

ON tableA.col\_name = tableB.col\_name;



**4. Full Join**

     Returns all records when there is a match in either left or right table



**Syntax in MySQL**

LEFT JOIN

UNION

RIGHT

&nbsp;  

SELECT \* FROM student as a

LEFT JOIN course as b

ON a.id = b.id

UNION

SELECT\* FROM student as a RIGHT JOIN course as b

ON a.id = b.id;







5\. Self Join

&nbsp;     It is a regular join but the table is joined with itself.





**Syntax**



SELECT column(s)

FROM table as a

JOIN table as b

ON a.col\_name = b.col\_name;





**# Union**

&nbsp;   - It is used to combine the result-set of two or more SELECT statements.

Gives UNIQUE records.





. To use it :



every SELECT should have same no. of columns

columns must have similar data types

columns in every SELECT should be in same order





Syntax

SELECT column(s) FROM tableA

UNION

SELECT column(s) FROM tableB







\# **SQL Sub Queries**



A Subquery or Inner query or a Nested query is a query within another SQL query.





It involves 2 select statements.





Syntax



SELECT column(s)

FROM table\_name

WHERE col\_name operator

( subquery );







**# MySQL Views**



* A view is a virtual table based on the result-set of an SQL statement.
* **\*A view always shows up-to-date data. The**
* 
**database engine recreates the view, every time a**

**user queries it.**













