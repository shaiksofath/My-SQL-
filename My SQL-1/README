								==>>@SQL<<==
new pas : shaik sofath

DATA:It is a collection of facts such as numbers,words, names,etc.., 
====
DATA BASE: These all data is stored in a data base(DB),DB is a collection of structured information or data stored electronically in a computer system, IT IS AN ORGANISED COLLECTION OF INFORMATION.
=========
DATA MANAGING (CRUD):
====================
Data can be,
C=>>CREATE
R=>>READ
U=>>UPDATE
D=>>DELETE
*This huge data is managed by DBMS
*Data stores in database in a "tabular format".
*the DB stored in a form of rows and columns.

DBMS: A DBMS is a collection of programs that allows users to create, manipulate, and maintain databases while ensuring data security, consistency, and integrity.
=====
EX: MySQL, Oracle, SQL Server, PostgreSQL.
==>>In short: A DBMS is software that acts as a bridge between users and the database, making data management easy, secure, and efficient.

RDBMS: Relational Data Base Management System is used to manage the RDBM.
=====
==>>RDBMS stores data in related tables and uses SQL to manage them efficiently.

SQL: is a query language used to manage relational data bases,by giving some query statements.
===
MYSQL : data base managment system. It is an RDBMS to store,retrive and modify data base using sql
====
STATEMENT FOR QUERY: SELECT * FROM STUDENT WHERE GRADE>90;   (ALL=*)

SQL HAS 5 DIFF LANGUAGES(COMMANDS)  : 
1.DDL : Data defination language (CREATE,DROP,ALTER,TRUNCATE)
2.DML : Data manipulation language (INSERT,DELETE,UPDATE)
3.DCL : Data controll language (GRANT,REVOKE)
4.TCL : Transaction control langauge (COMMIT,ROLLBACK,SAVE POINT)
5.DQL : Data query lnaguage (SELECT)


CARDILANILITY RATIO : ratio's like 1:1 , 1:many, many:1 ,many:many.
====================
Tangible entities : which has physical existence 
Intangible : which dont have physical existence
		ENTITY
	   1.Strong entity (doesnt depend on any other entity)[rectangle]
	   2.Weak entity (depends)[double rectangle]
			ATTRIBUTES and there are types in them


COMMANDS : 
========
#CREATE
#DROP
#SELECT
#USE
#ALTER : used to alter the structure of datta base 
#TRUNCATE : used to remove all records from a table 
#INSERT
#UPDATE
#DELETE
#GRANT : gives user's acces to database
#REVOKE : withdraw user's access given by GRANT command
#COMMIT : commits a transaction 
#ROLLBACK : rollbacks transaction
#SAVEPOINT : set a save point within the transaction.
#CREATE DATABASE;
#CREATE TABLE_NAME();
#USE DATABASE_NAME;
#DESCRIBE TABLE_NAME;
#DROP TABLE NAME;  {TABLE SHOULD WRITE}
#CREATE TABLE ....;
#NOT NULL
#use ALTER TO ADD COLOUMN OR DELETE COOLUMN ..
synt: 
ALTER TABLE <table name> ADD  coloumn_name datatype constarints;
 			DROP coloumn _name 
			MODIFY  coloumn_name datatype constarints;
#INSERT INTO table-name(coloumn1,coloumn2,..)
#VALUES(value1,value2,..);
#FROM
#SELECT * used to fetch the data of all coloums.


How to see which data base is currently in use by using 
#Select database();
To select data from database we should use " SELECT "and if we want all data from table then we should use "*".
#SELECT  * FROM STAFF_LIST;  
To create data base we use as follow using command "CREATE"
#CREATE DATABASE UNIVERSITY;
To use it as my current data base we should do as using command "USE"
#USE UNIVERSITY;
So now university is our current data base, to check the matter which is inside the UNIVERSITY we use command as "SHOWTABLES"
#SHOW TABLES;
We can remove our data base by using command "DROP" 
#DROP DATABASE UNIVERSITY; 

TO CREATE A TABLE WE HAVE DIFFERENT SYNTAX :
 CREATE TABLE <table-name>
(
	<coloumn-name1><data-type(size)><constraint>;
	<coloumn-name2><data-type(size)><constraint>;
	<coloumn-name3><data-type(size)><constraint>;
);

**  
CREATE DATABASE SOFATH;  \\creates new data base 
USE SOFATH;       \\using current data base 
SHOW TABLES;	   \\finding details in the database
DROP DATABASE SOFATH;	    \\ PERMANENTLY deleting database 


DATA TYPES : 
1.Numeric 
2.Date & time
3.Strings
 
   1.Numeric : 
TINYINT (4)		
SMALLINT (5)
MEDIUMINT (9)
INT    (11)
BIGINT  (20)

UNDER NUMERIC WE HAVE THE DIFFERNT DATATYPES 
1.DECIMAL(P,S) P=precision , S=scale 
 ex; price DECIMAL(5,2) answer is = 000.00

2. FLOAT(M,D) M=length , D=decimal
#decimal precision can go to 24 places.
  ex; price FLOAT(6,2) it has 6digits with 2 decimal values 
   #float has the default values (M,D) -> (10,2)
if you insert (6,3) into 999.0009 the approx result is 999.001
#float numeric gives the approx values if we give this type of values.


3. DOUBLE(M,D) M=length , D=decimal
#decimal precision can go to 53 places
#same it also has the default values (M,D)->(16,4)

    2.DATE AND TIME :
 
              FORMAT
DATE          YYYY-MM-DD
TIME	      HH:MM:SS
DATE&TIME     YYYY-MM-DD HH:MM:SS , here we just give timing to it 
TIMESTAMP     YYYY-MM-DD HH:MM:SS , here it converts the time into UTC.ex; USA and INDIA
  

	3.STRING DATA TYPES :
ex; name,email,address,images,audios,videos
TYPES ARE : 
CHAR(M)		FIXED LENGTH STRING	range:255 CHARACTERS 
VARCHAR(M)	VARIABLE LENGTH STRING      65,535CHARA
BLOB		LARGE BINARY DATA  	    65,535BYTES (IMAGES,VIDEOS...)	
(binary large object)
ENUM		LIST OF POSSIBLE VALUES	     65,535DISTINCT VALUES 
SET			"			"	VALUES

#differnce btw set and enum is nothing but here enum used to choose only "SINGLE" value from specified values ex; OPTION ENUM('ONE','TWO','THREE')
but SET is used to chose multiple values from the specified values like: 'one,two'


	*CONSTRAINTS : 
-----------------------
# CONSTARINTS means nothing but some rules where the user must follow 
ex; while creating gmail account if we enter already existed acc then it tells us to it already exists so this one of the constraints,and while 
setting pas it askd it must have the characters like that..

in MYSQL it provides us various types they are :
 1. NOT NULL
 2. UNIQUE
 3. PRIMARY KEY means (NOT NULL + UNIQUE) and one table can have only one primary key , it has to be a unique and foriegn key need not to be unique.
 4. FORIEGN KEY is the table from which we can use as primary key and fetching it from another table. (REFERENTIAL INTRGRITY) means we are referring it with another table.
 5. CHECK() checks	 it has accepting particular condition
 6. DEFAULT
 7. AUTO_INCREMENT (automatically increment the values that we are going to insert ) 

Key Constraints in MySQL:
==========================

Key constraints are used to uniquely identify records and maintain relationships between tables.

1. PRIMARY KEY:
-----------------
Uniquely identifies each row in a table.
Cannot contain NULL values.
A table can have only one primary key.

Example:

CREATE TABLE Student (
    id INT PRIMARY KEY,
    name VARCHAR(50)
);
id	name
101	Sofath
102	Rahul

Here, id is unique for every student.

2. FOREIGN KEY
Creates a relationship between two tables.
The foreign key value must exist in the referenced table's primary key.

Example:

Department Table

CREATE TABLE Department (
    dept_id INT PRIMARY KEY,
    dept_name VARCHAR(50)
);

Student Table

CREATE TABLE Student (
    id INT PRIMARY KEY,
    name VARCHAR(50),
    dept_id INT,
    FOREIGN KEY (dept_id) REFERENCES Department(dept_id)
);

Here, dept_id in Student is a foreign key.

3. UNIQUE KEY
Ensures all values in a column are unique.
Unlike a primary key, it can allow NULL values (depending on DBMS).

Example:

CREATE TABLE Employee (
    emp_id INT PRIMARY KEY,
    email VARCHAR(100) UNIQUE
);

No two employees can have the same email.

4. COMPOSITE KEY
A primary key made of multiple columns.

Example:

CREATE TABLE Enrollment (
    student_id INT,
    course_id INT,
    PRIMARY KEY (student_id, course_id)
);

The combination of student_id and course_id must be unique.

5. CANDIDATE KEY
A column (or set of columns) that can uniquely identify a row.
One candidate key is chosen as the primary key.

Example:

Roll No	Aadhaar No	Name
101	123456	Sofath

Both Roll No and Aadhaar No can uniquely identify a student.

Candidate Keys:

Roll No
Aadhaar No

Primary Key:

Roll No (chosen one)
6. ALTERNATE KEY
Candidate keys that are not selected as the primary key.

Example:
If Roll No is the primary key, then Aadhaar No becomes an alternate key.

Quick Exam Table
Key	Unique?	NULL Allowed?	Purpose
Primary Key	Yes	No	Uniquely identifies rows
Foreign Key	No	Yes	Creates relationship
Unique Key	Yes	Usually Yes	Prevents duplicates
Composite Key	Yes	No	Combination of columns
Candidate Key	Yes	No	Possible primary keys
Alternate Key	Yes	No	Candidate key not chosen
Easy Trick to Remember

PCFACU

P → Primary Key
C → Candidate Key
F → Foreign Key
A → Alternate Key
C → Composite Key
U → Unique Key

COMMANDS :

INSERT VALUES : 
=================


INSERT INTO student(name,age,grade,si_no)VALUES('VISHVAK',20,96,2); randomly we can enter the matter by using this.
ERROR 1054 (42S22): Unknown column 'si_no' in 'field list'
mysql> INSERT INTO student (name,age,grade,s_id) VALUES('VISHVAK',20,94,2);
Query OK, 1 row affected (0.00 sec)

mysql> INSERT INTO student VALUES(3,'DHEERAJ',18,76);
Query OK, 1 row affected (0.00 sec)

mysql> INSERT INTO student VALUES(4,'REHMAN',20,98);
Query OK, 1 row affected (0.00 sec)

mysql> INSERT INTO student VALUES(5,'RAMESH',30,55);
Query OK, 1 row affected (0.00 sec)

mysql> SELECT * FROM student;
+------+---------+------+-------+
| s_id | name    | age  | grade |
+------+---------+------+-------+
|    1 | SOFATH  |   19 | 99.00 |
|    2 | VISHVAK |   20 | 94.00 |
|    3 | DHEERAJ |   18 | 76.00 |
|    4 | REHMAN  |   20 | 98.00 |
|    5 | RAMESH  |   30 | 55.00 |
+------+---------+------+-------+
 

mysql> INSERT INTO student (s_id,name,age) VALUES(9,'DADA',30); here i have
 not provided one coloumn. 
Query OK, 1 row affected (0.00 sec)

mysql> SELECT * FROM student;
+------+---------+------+-------+
| s_id | name    | age  | grade |
+------+---------+------+-------+
|    1 | SOFATH  |   19 | 99.00 |
|    2 | VISHVAK |   20 | 94.00 |
|    3 | DHEERAJ |   18 | 76.00 |
|    4 | REHMAN  |   20 | 98.00 |
|    5 | RAMESH  |   30 | 55.00 |
|    9 | DADA    |   30 | 90.00 |
+------+---------+------+-------+



*AUTO_INCREMENT can be applied only on PRIMARY KEY coloumn 
 

mysql> INSERT INTO student VALUES ('MONARCH',100,99.9);
ERROR 1136 (21S01): Column count doesn't match value count at row 1
mysql> INSERT INTO student(name,age,grade) VALUES ('MONARCH',100,99.9);
Query OK, 1 row affected (0.01 sec)

mysql> SELECT * FROM student;
+------+---------+------+-------+
| s_id | name    | age  | grade |
+------+---------+------+-------+
|    1 | SOFATH  |   19 | 99.00 |
|    2 | VISHVAK |   20 | 94.00 |
|    3 | DHEERAJ |   18 | 76.00 |
|    4 | REHMAN  |   20 | 98.00 |
|    5 | RAMESH  |   30 | 55.00 |
|    9 | DADA    |   30 | 90.00 |
|   10 | MONARCH |  100 | 99.90 |
+------+---------+------+-------+



 

CANDIDATE KEY: in this key,the coloumns which has same conditions like primary key is called as candidate key like in email coloumn 
               each person has diff email  ids and for ssn also diff numbers like that. The coloumn which has uniqiue and no null 
		values is called candidate key.

ex;


+------+---------+------+-------+-------+
| s_id | name    | age  | grade |ssin
+------+---------+------+-------+-------+
|    1 | SOFATH  |   19 | 99.00 |12224
|    2 | VISHVAK |   20 | 94.00 |19595
|    3 | DHEERAJ |   18 | 76.00 |98444			HERE IN THIS TABLE s_id ,ssin is "CANDIDATE KEY"
|    4 | REHMAN  |   20 | 98.00 |34234
|    5 | RAMESH  |   30 | 55.00 |67876
|    9 | DADA    |   30 |  0.00 |12312
|   10 | MONARCH |  100 | 99.90 |66667
+------+---------+------+-------+-------+



**DIRECT ONE PROBLEM** :




CREATE DATABASE SOFATH;
USE SOFATH;
CREATE TABLE student(
id INT PRIMARY KEY,
name VARCHAR(50) NOT NULL,
age INT,
grade decimal(4,2)
);
INSERT INTO student (id,name,age,grade) VALUES(1,'sofath',19,99.9);
ALTER TABLE student MODIFY id INT AUTO_INCREMENT; //USED ONLY FOR PRIMARY KEY.
INSERT INTO student (name,age,grade)VALUES ('raj',29,98.0);
INSERT INTO student (name,age,grade) VALUES('dada',27,89.6);
INSERT INTO student(name,age,grade) VALUES ('booyah',72,90);
select * FROM student; 

***********************************************
PRIMARY KEYS 

"PRIMARY KEY "IS OF TWO TYPES THEY ARE 
1.SURROGATE KEY
2.NATURAL KEY

#THE KEYS WHICH ARE GENERATED AUTOMATICALLY IS CALLED AS "SURROGATE KEY" BY USING AUTOINCREMENT CONSTRAINT IS CALLED SURROGATE KEY.
#THE KEYS WHICH ARE NOT GENERATED AUTOMATICALLY IS CALLED AS "NATURAL KEY" ex; EMAIL,SSN 


SIMPLE PRIMARY KEY : which has only one primary key is calles simple primary key.
COMPOSITE PRIMARY KEY : which has more than one primary key is called composite primary key.


COMPOSITE KEY EXAMPLE:
CREATE DATABASE MONARCH;
USE MONARCH;
CREATE TABLE student(
id TINYINT,
name VARCHAR(20),
age tinyint,
grade decimal(4,2),
PRIMARY KEY(id,name)
);
DESCRIBE student;
ALTER TABLE student DROP PRIMARY KEY;
DESCRIBE student;
ALTER TABLE student ADD PRIMARY KEY(id,name);
DESCRIBE student;
INSERT INTO student VALUES(1,'john',67,98.9);
INSERT INTO student VALUES (2,'TATE',69,88);
INSERT INTO student VALUES(1,'john',67,98);  //DUPLICATE NO ALLOWED

SELECT *FROM student;

*******************************************************
 To add a column to the existing table 
=========================================== 
SYNTAX:  
           ALTER TABLE <table-name>ADD<column-name><data-type><constraint>
---------------------------------------------------------------------------------
FORIEGN KEY :
- -  - - - -
WHICH IS USED TO RELATE OR LINK TWO TABLE,

CREATE DATABASE SOFATH;
USE SOFATH;
CREATE TABLE courses(
c_id varchar(10) PRIMARY KEY,
name varchar(20),
rating decimal(2,1)
);
CREATE TABLE student(
s_id tinyint PRIMARY KEY,
name varchar(10),
age tinyint,
grade decimal(4,2),
c_id varchar(20) 
,
FOREIGN KEY (c_id) REFERENCES courses (c_id)
);
describe table student;
INSERT INTO courses VALUES('1J','JAVA',4.6);
INSERT INTO courses VALUES('2P','PYTHON',4.7);
INSERT INTO courses VALUES('3JFS','JAVA FS',4.8);
INSERT INTO courses VALUES('4PFS','OYTHN FS',4.9);
SELECT * FROM courses;
INSERT INTO student VALUES(1,'john',21,78,'1J');
INSERT INTO student VALUES(2,'mike',20,68,'1J');
INSERT INTO student(s_id,age,grade,c_id) VALUES(3,21,89,'2P');
INSERT INTO student VALUES(4,'andy',43,89,'4PFS');
SELECT * FROM student;

*********************************************************************8



UPDATE : 
SYNTANX: UPDATE Table_name  SET column = value WHERE(CONDITION);
EX;

SET SQL_SAFE_UPDATES = 0;
update student SET grade=90 WHERE(grade>80);
SELECT * FROM student; 


ex;
UPDATE student SET s_id=6,name='kiran' WHERE (age=43);  
UPDATE student SET name= 'SOFATH';
***************************************************************************

DELETE : 
SYN: DELETE FROM <table_name> WHWERE (CONDITION);
DELETE FROM student WHERE(s_id=1);

** ALTER TABLE student DROP grade;   \\ it removes all grade coloumn 
*****************************************************

TRUNCATE: ALSOO SAME AS DELETE 
EX;
TRUNCATE TABLE student; \\deletes all student table 

*****************************
ARITHEMATIC OPERATORS
:
SELECT 11 * 89;
OUTPUT: 
11 * 89

ALIASING : means which is used to change coloumns,tables names temporarily.
***********************************************************
normal example : (6.0)


USE SOFATH;
CREATE TABLE department_table(
dept_id int primary key,
dept_name varchar(50),
mrg_id tinyint
);
CREATE TABLE employee_table(
emp_id tinyint primary key,
first_name varchar(50),
last_name varchar(50),
email varchar(50),
hire_date date,
salary int,
dept_id int
,
FOREIGN KEY (dept_id) REFERENCES department_table (dept_id)
);
INSERT INTO department_table VALUES(20,'sales',8);
INSERT INTO department_table VALUES(30,'Executive',4);
INSERT INTO department_table VALUES(40,'Shipping',4);
INSERT INTO department_table VALUES(50,'Marketing',3);
INSERT INTO department_table VALUES(70,'accounting',2);
INSERT INTO department_table VALUES(80,'IT',1);
describe table department_table;
select*from department_table;
INSERT INTO employee_table VALUES(1,'kelly','davis','davis@gmail.com','2021-01-22',78000,80);
INSERT INTO employee_table VALUES(2,'mike','whalenn','mike@gmail.com','2021-06-30',84200,50);
INSERT INTO employee_table VALUES(3,'ninja','hatori','ninja@gmail.com','2021-05-12',66000,80);
INSERT INTO employee_table VALUES(4,'hamara','umiko','umiko@gmail.com','2019-07-16',67000,70);
INSERT INTO employee_table VALUES(5,'shinchan','nohara','nohara@gmail.com','2018-09-22',71000,80);
INSERT INTO employee_table VALUES(6,'motu','moto','motu@gmail.com','2019-08-13',89000,50);
INSERT INTO employee_table VALUES(7,'kenichi','nick','nick@gmail.com','2021-02-23',50000,20);
INSERT INTO employee_table VALUES(8,'tom','taylor','tom@gmail.com','2020-09-28',98000,20);
select * from employee_table;
select first_name as fn ,last_name as ln,salary+1000 FROM employee_table;  ///
select first_name,last_name,salary+dept_id from employee_table;
select dept_id=80,salary+2000 from employee_table;
select hire_date='2021-01-22' from employee_table;
select hire_date>'2021-01-22' from employee_table;
select first_name,dept_id=80,salary/2 as half,salary/4 as quarterly from employee_table;
UPDATE salary SET = NULL WHERE emp_id=6;



O.P :  all done here not only upper one OK!
_________________________________________________________________________________________________
emp_id  first_name   last_name         email                 hire_date	   salary    dept_id
_________________________________________________________________________________________________
'1' ,  'kelly'   ,  'davis'   ,  'davis%%&&@gmail.com'  ,  '2021-01-22' , '190000' ,  '80'
'2' ,  'mike'    ,  'whalenn' ,  'mike@gmail.com'       ,  '2021-06-30' , '78000' ,  '50'
'3' ,  'ninja'   ,  'hatori'  ,  'ninja_&__@gmail.com'  ,  '2021-05-12' , '66000' ,  '80'
'4' ,  'hamara'  ,  ' umiko'  ,  'umiko%&&@gmai%l.com'  ,  '2019-07-16' , '67000' ,  '70'
'5' ,  'shinchan',  'nohara'  ,  'nohara@gmail.com'     ,  '2018-09-22' , '71000' ,  '80'
'6' ,  'motu'    ,  'moto'    ,  'sofath_&@gm_ail.com'  ,  '2019-08-13' , '69000' ,  '50'
'7' ,  'kenichi' ,  'nick'    ,  'nick@gmail.com'       ,  '2021-02-23' , '50000' ,  '20'
'8' ,  'tom'     ,  'taylor'  ,  'tom@gmail.com'        ,  '2020-09-28' , '98000' ,  '20'


****************************************************************************************************************

KEYWORD OPERATORS:
*LIKE
*DISTINCT
*IS NULL
*IN
*BETWEEN AND


1.DISTINCT : it doesnt repeats the repeated value gives only one value 
ex; 42,42,56,4,45
then here it gives only one time 42 and output is 42,56,4,45.
SYNTAX: SELECT DISTINCT salary FROM employee_table;

2.BETWEEN AND: used to get values inbetween ranges
ex; SELECT salary FROM employee_table WHERE salary BETWEEN 60000 AND 70000;
EX; SELECT salary FROM employee_table WHERE salary NOT BETWEEN 60000 AND 70000; //here we get the values out of the range.


3.IN: set membership operator
syntax: SELECT <coloumn_name> FROM table_name WHERE coloumn_name IN (value1,value2,...);
ex;SELECT first_name,salary FROM employee_table WHERE salary IN (78000,71000,50000);

Q. want output only those range of salary members which have given ?
ans. SELECT first_name,salary FROM employee_table where salary  NOT IN(78000,66000,50000);  


4. IS NULL : used to retrieve the null values 
syntacx: SELECT coloumn_name FROM table_name WHERE coloumn_name IS NULL;

5. LIKE
syntax : SELECT coloumn_name FROM employee_table WHERE coloumn_name LIKE 'ANY ALPAHABETS%'
SELECT first_name,last_name FROM employee_table WHERE first_name LIKE 'ke%'; \\used to find name with first two alphabets
SELECT first_name,last_name FROM employee_table WHERE first_name LIKE '_o%';  \\ used to find name with 2nd alphabet
SELECT first_name,last_name FROM employee_table WHERE first_name LIKE '%u'; \\used to find name which has last alphabet
SELECT first_name,last_name FROM employee_table WHERE first_name LIKE '%el%'; \\used to give output which has middle or alphabet which has particular alphabets;
SELECT first_name,last_name FROM employee_table WHERE first_name LIKE 'k__%'; \\used to give output where the name has atleast 3 characters which are starting with 'k'.
SELECT first_name,last_name FROM employee_table WHERE first_name LIKE 'k%';  \\ this also gives the same output as upper case but if they ask atleast characters no use of this.
SELECT first_name,last_name FROM employee_table WHERE first_name LIKE '%n__'; \\ used to find last third character
SELECT first_name,last_name FROM employee_table WHERE first_name LIKE '%a_a'; \\ whose name has  last 3rd and last character is same.
SELECT first_name,last_name FROM employee_table WHERE last_name LIKE '__h%a'; \\ "     ""   ""   startting  3rd   ""   "           " .
SELECT first_name,last_name FROM employee_table WHERE first_name LIKE '%ll%'; \\ which has two double l's ex;KELLY.
SELECT first_name,last_name FROM employee_table WHERE first_name LIKE '__l_y'; \\ which has 5 characters and which has 3rd as l an end with y only.
SELECT first_name,last_name FROM employee_table WHERE first_name LIKE '%a%a%'; \\ to find which name has double time repeated 'a'.
SELECT first_name,salary FROM employee_table WHERE salary LIKE '______'; \\ used to find 6 digit salary from table .
SELECT first_name,salary FROM employee_table WHERE salary LIKE '1_____'; \\first digit starts with 1.
**SELECT first_name,hire_date,salary FROM employee_table WHERE hire_date like '2019%'; \\used to find in that year who are joined.
SELECT first_name,hire_date,salary FROM employee_table WHERE hire_date like '%06%'; \\ who are hired in june month only.
SELECT first_name,hire_date,salary FROM employee_table WHERE hire_date like '____-06%'; \\ same as above.
SELECT first_name,hire_date,salary FROM employee_table WHERE salary like '%000'; \\ whose last digits ends with '000'.
SELECT first_name,hire_date,salary FROM employee_table WHERE first_name not like '_____'; \\ whose fisrt name is not 5charaters it may more or less.
SELECT first_name,hire_date,salary FROM employee_table WHERE first_name not like 'm%'; \\ whose frist name not begin with 'm'
**SELECT first_name,hire_date,salary FROM employee_table WHERE first_name like '%a' AND first_name NOT LIKE '%k'; \\ ends with 'a' but not begin with 'k'.

***********************************************

ESCAPE :

used to fetch such values which has special symbols wild cards symbols (%,_) part of the table. 

EX;

SELECT first_name,email FROM employee_table WHERE email LIKE '%&_%' ESCAPE '&'; // used to fecth (_) symbol from table
SELECT first_name,email FROM employee_table WHERE email LIKE '%&_%' ESCAPE '&'; // "    "    "   (%) "       "    "  .
SELECT first_name,email FROM employee_table WHERE email LIKE '%*%*%%' ESCAPE '*'; // to find two consecutive (%%).
SELECT first_name,email FROM employee_table WHERE email LIKE '%*_*_%' ESCAPE '*'; // to find two consecutive (__).
SELECT first_name,email FROM employee_table WHERE email LIKE '%*_%*_%' ESCAPE '*'; // used to find two (__).
SELECT first_name,email FROM employee_table WHERE email LIKE '%&%';  // used to find special symbols not wild card symbols(_,%).
***************************************************
COCATENATION (||): IN MYSQL || NOT WORKING SO USE CONCAT() 
 Conacatenation means used to join two values or merge is called conacatenation.
EX;
10||20 = 1020 
synatx : SELECT coloumn1||coloumn2 FROM table_name;
SELECT concat(first_name,last_name) FROM employee_table;
EX;

SELECT concat(first_name,' GETS ',salary,' AS SALARY') FROM employee_table; \\ gives output as kelly GETS 70000 AS SALARY and all names like this.,,,
SELECT concat(' EMPLOYEE  ',first_name,' is HIRED ON ',hire_date,' AND SALARY IS : ',salary) FROM employee_table;ynuujop;
select CONCAT('motu','shinchan')AS 'catenation';  //to concate two names
******************************************
LIMIT : 
WE CAN LIMIT ANY NO.OF RECORDS BY USING IT.
 EX;
SELECT CONCAT(first_name,last_name,email)AS details from employee_table LIMIT 2; // Gives first 2 names of table.
## SELECT first_name,last_name FROM employee_table ORDER BY emp_id DESC LIMIT 5; // GIVES LAST 5 NAMES IN TABLE WITHOUT USING OFFSET.
*******************************************8
OFFSET : 
It gives particular out put upto our given LIMIT to it if we give offset 2 and limit 2 then it gives 3,4 record data. 
 EX;
SELECT CONCAT(first_name,last_name,email)AS details from employee_table LIMIT 2 OFFSET 2;//it gives 3,4 DATA
***SELECT CONCAT(first_name,' ',last_name,' ',' ',email)AS details from employee_table LIMIT 1,5; // HERE 1 is "OFFSET" and 5 is "LIMIT".
SELECT* FROM employee_table LIMIT 5 OFFSET 3; \\ GIVES OUTPUT FROM 4,5,6,7,8
**********************************************************************************

QUERIES exmaples : 

#SELECT first_name,last_name,salary FROM employee_table WHERE salary>60000 AND first_name NOT LIKE ('%a' or'%u');
#SELECT first_name,dept_id,salary FROM employee_table WHERE dept_id IN (80,50) AND salary*6>500000; 
#SELECT first_name,last_name,dept_id,hire_date,salary FROM employee_table WHERE first_name NOT LIKE'%Y' AND hire_date LIKE '2021%' AND dept_id BETWEEN 20 AND 80;
#SELECT first_name,dept_id,salary FROM employee_table WHERE dept_id IN (80,50) AND salary BETWEEN 50000 AND 70000;
#SELECT CONCAT(first_name,' ',last_name)AS full_name from employee_table WHERE salary BETWEEN 40000 AND 200000 AND first_name LIKE 'K%Y' AND email IS NOT NULL
********************************************************************************** 
ORDER : 
which is used to get the particular column in order wise like ascending or descending 
syntax : SELECT coloumn1,coloumn2...
FROM table_name 
ORDER BY (coloum1,coloum2,...ASC/DESC);

NULL: incase if we having null value in table then we get the null in FIRST if we keep ASCENDING ORDER bcuz it is least value.
****


EX;
SELECT salary from employee_table ORDER BY(salary); \\ HERE IT GIVES RESULT IN ASCENDING ORDER BY DEFAULT IT STORES IN ASCENDING ORDER ONLY.
SELECT salary from employee_table ORDER BY(salary) DESC; \\ GIVES DESCENING ORDER 
SELECT first_name from employee_table ORDER BY(first_name) DESC; //it can be sorted in alphabets orders 
SELECT salary from employee_table ORDER BY salary ASC;
SELECT first_name,hire_date from employee_table ORDER BY first_name DESC,hire_date ASC; \\ WE CAN FETCH DATA ONE IN ASC AND OTHER IN DESC BY THIS WAY.
SELECT CONCAT(first_name,last_name) as'FULLNAME' from employee_table ORDER BY first_name ASC,last_name ASC;

SYNTAX FOR USING ORDER BY CLAUSE FOLLOWED BY LIMIT : 
*****************************************************
 SELECT coloumns FROM table_name ORDER BY coloumns ASC/DESC LIMIT no.of rows OFFSET value.


HACKERANK ;
-----------
 
SELECT DISTINCT CITY FROM STATION WHERE(CITY LIKE'A%'OR CITY LIKE'E%'OR CITY LIKE'I%'OR CITY LIKE'O%'OR CITY LIKE'U%')AND(CITY LIKE '%A' OR CITY LIKE'%E' OR CITY LIKE'%I' OR CITY LIKE'%O' OR CITY LIKE'%U');	


FUNCTIONS : 
***********
***********
It is used as ,
*code reusability
*saves time and effort
*reduces rework 
functions are builtin functions bcus they already built in MYSQL.
THERE SOME FUNCTIONS : 
1.STRING FUNCTIONS
2.NUMERIC
3.DATE
4.CONTROL FLOW
5.CONVERSION
6.AGGREGATE

1.STRING FUNCTIONS :
____________________ 
EX;
CASE MANIPULATION : 
1.UPPER()
2.LOWER() 
*keyword : UPPER()
------------------
SELECT UPPER(first_name) FROM employee_table; // HERE we get first_name column names in UPPER CASE letters 
SELECT UPPER('motu'); //gives MOTU
* KEYWORD :LOWER()
------------------
SELECT LOWER(first_name) FROM employee_table; //in lower case we get the data

*Keyword:LENGTH: used to find the length of words which are i inside/outside of table.
----------------
EX;
SELECT LENGTH('RONALDO'); // gives 7
SELECT first_name,LENGTH(first_name) as 'len' FROM employee_table; //NAME AND LEN COLOUMN SEPARATELY
output:
 first_name len
----------------
  kelly	    5
  mike	    4 
  ninja	    5
  hamara    6
  shinchan  8
  motu	    4
  kenichi   7
  tom	    3

ex;** SELECT first_name,salary from employee_table WHERE length(salary)=5; // without using like function we can get salary of those having 5 digit salary.
output: 
mike	78000
ninja	66000
hamara	67000
shinchan	71000
motu	69000
kenichi	50000
tom	98000

keyword: CONCAT_WS : use separator to separate the values.
--------------------
ex;
SELECT CONCAT_WS(' ',first_name,last_name) AS 'DATA' FROM employee_table;

Keyword : SUBSTRING()
---------------------
 SYNTAX : SUBSTRING('string',start,length)
ex;
*SELECT SUBSTRING('RONALDO',2,5) AS 'G.O.A.T'; // gives output as ONALD.
*SELECT SUBSTRING('RONALDO',2) AS 'G.O.A.T'; // WE GET THE OUTPUT AS ONALDO BCUZ WE DID NOT GAVE ANY LENGTH TO IT SO..
*SELECT first_name,SUBSTRING(first_name,1,1) AS 'first_letter'FROM employee_table; // first name and first_letter only.
*SELECT first_name,SUBSTRING(first_name,-1) AS 'last_letter'FROM employee_table;  // gives last letter from the table of first name here -1 is the index of last letter. TO GET LAST LETTER WE CAN USE LENGTH OF ALSO
**SELECT first_name,SUBSTRING(first_name,length(first_name)) AS 'last_letter'FROM employee_table;  // this the example by using length keyword.
* SELECT first_name from employee_table WHERE SUBSTRING(first_name,1,1) IN ('a','h','m','e','i','o','u'); // to find the vowel starting strings.


***SELECT first_name FROM employee_table WHERE SUBSTRING(first_name,1,1)='M'; // used to select the firsrt name in table where first character strts with 'm' without LIKE operator.
**SELECT first_name FROM employee_table WHERE SUBSTRING(first_name,1,1) IN ('a','e','i','o','u');  // get vowels starting character 
*SELECT last_name FROM employee_table WHERE SUBSTRING(last_name,-2,1)  not IN ('a','e','i','o','u');  // whose last but 1 character is not vowel..!
^*^SELECT CONCAT(UPPER(SUBSTRING(first_name,1,1)),lower((SUBSTRING(first_name,2)))) as 'UL' from employee_table;  // frist name of all employees first character with upper case. 
*^*SELECT CONCAT(LOWER(SUBSTRING(first_name,1,1)),upper((SUBSTRING(first_name,2)))) as 'UL' from employee_table;  first name of all employees first character lower and remaining upper
*^*SELECT CONCAT(UPPER(SUBSTRING(first_name,LENGTH(first_name)/2)),LOWER(SUBSTRING(first_name,length(first_name)/2+1)))FROM employee_table;  gives half in upper and remaining in lower.
**SELECT SUBSTRING(CONCAT(first_name,last_name),5,9) FROM employee_table; // after concatenate query the characters from 5 and 9

Keyword : TRIM()
----------------
Used to remove the unwanted characters,numbers,spaces etc.., from the DATABASES for the optimization of data.
IT HAS 
LTRIM() :used to remove intiall charater
RTRIM() : used to remove trail character

EXAMPLE : 
*SELECT TRIM(LEADING 'D' FROM 'DAVID') AS 'TRIM'; // IT REMOVES THE FIRST CHARACTER "D"
*SELECT TRIM(TRAILING 'D' FROM 'DAVID') AS 'TRIM'; // "    "       "  LAST   "        "
*SELECT TRIM(BOTH'D' FROM 'DAVID') AS 'TRIM';  // REMOVES THE BOTH D's FROM STRING if we not give BOTH also it removes both D's it is dafault.
*SELECT TRIM('D' FROM 'DAVID') AS 'TRIM';   //   if we not give BOTH also it removes both D's it is dafault.
*SELECT TRIM(' DAVID') AS 'TRIM'; // removes the space from first character. 
*SELECT TRIM(TRAILING ' 'FROM ' DAVID ') AS 'TRIM'; // BY this we can remove the particular whitespaces characters.
*SELECT LTRIM('  DAVID       ') AS 'TRIM'; // IT removes the whitespace from the leading character i mean 1st position.
*SELECT RTRIM('  DAVID       ') AS 'TRIM'; // "    "       "     '"              LAST        "             JUST LIKE TRAILING.
*SELECT TRIM(first_name) from employee_table; // REMOVES ALL THE LEADING SND TRAILING WHITESPACES.

Keyword :REPLACE() :  Used to replace the string where we want to change 
---------------------
syntax : REPLACE(string,from_string,new_string);

ex;
SELECT REPLACE(first_name,'a','@') AS 'RL'FROM employee_table; // it replaces a to @ in first_name
SELECT REPLACE(first_name,'a',' ') AS 'RL'FROM employee_table; // replaced with empty space 
SELECT REPLACE('soon','s','m'); // replaces from soon to moon.
SELECT REPLACE('boat','b','fl'); // replces to boat to float 
SELECT REPLACE('jack and jill','j','h');  // replaces .
  first it is used to remove the safe made ** SET SQL_SAFE_UPDATES=0;  ///
**UPDATE employee_table SET email =REPLACE(email,'gamil','gmail') where emp_id is NOT NULL; // replaces  gamil to gmail
SELECT REPLACE('TAP@GMIAL.COM','GMIAL','GMAIL'); // IT CHANGES THE GMIAL TO GMAIL
______________________________________________________________________________________________________________
*********SELECT REPLACE(REPLACE('(987)654321',')',''),'(',''); // used to remove the () from number********
--------------------------------------------------------------------------------------------------------------

KEYWORD : INSTR() : TO FIND THE PARTICULAR CHARACTERS PRESENT IN STRING OR NOT ! it just specifies the positions of the particular characters in the string 
-------------------
SYNT : INSTR(STRING,SUB_STRING);
ex;
SELECT first_name,INSTR(first_name,'n') from employee_table; 
O.P :
*****
  kelly  	0
  mike 	        0
  ninja  	1
  hamara  	0
  shinchan  	4
  motu  	0
  kenichi  	3
  tom	        0

SELECT INSTR('MYSQLISEASY','EASY'); // it selects the position of EASY, and gives the 8
SELECT INSTR('MYEASYQLISEASY','EASY'); // IF IOT IS LIKE THIS THEN IT SELECTS THE STARTING EASY.
SELECT first_name from employee_table WHERE INSTR(first_name,'n')>0;  // it selects the names of those who has the letter n in thier names and i given 0 bcz value must be >0

SELECT first_name,LENGTH(first_name)-LENGTH(REPLACE(first_name,'n','')) FROM employee_table where INSTR(first_name,'n');  // it gives the occurences of 'n' in the first_name.
output:
  ninja  	2
  shinchan  	2
  kenichi  	1

SELECT first_name, LENGTH(first_name)-LENGTH(REPLACE (lower(first_name),'a','')) from employee_table WHERE INSTR(first_name,'a')>0;  // get output occurences of a 
NOTE : instr() and replace are case sensitive for that case we should use above example.
*****

**SELECT first_name, LENGTH(first_name)-LENGTH(REPLACE (lower(first_name),'a','')) from employee_table WHERE INSTR(first_name,'a')>0;// IN THIS EXAMPLE it finds where a occurs atleast twice .

keyword: LOCATE() :
********************
SELECT LOCATE('k',first_name,3)FROM employee_table; // gives output at where the 3rd position character k is present.

keywor : REVERSE() : 
*********************
used to reverse the strings.
syntax : REVERSE();
ex:
SELECT REVERSE(first_name) from employee_table;
** SELECT first_name from employee_table where REVERSE(first_name)=first_name; // query to select those names which are having palindrome .
 keyword : REPEAT() : 
*********************
USED TO REPEAT THE STRING 
SYN : REPEAT(string,number)
EX : 
 SELECT REPEAT(first_name,2) from employee_table; 
** SELECT REPEAT('***_***',3); 



LEFT() :  used to ch
---------
 SYN: LEFT(string,length)
ex : 
SELECT first_name from employee_table WHERE SUBSTRING(first_name,1,1) IN ('a','h','m','e','i','o','u'); // CAN WRITE IN ANOTHER FUNCTION ALSO THAT IS LEFT() IN BELOW EX
SELECT first_name from employee_table where LEFT(first_name,1) in  ('a','h','m','e','i','o','u');
SELECT LEFT('MYSQL IS EASY',5); // display mysql from mysql is easy.

RIGHT() :
---------
SELECT first_name from employee_table WHERE SUBSTR(first_name,-1) IN ('a','e','i','o','u'); // INSTEAD OF DNG THIS WE HAVE BELOW
SELECT first_name from employee_table WHERE RIGHT(first_name,1) IN ('a','e','i','o','u'); // GETS SAME OUTPUT AS ABOVE

LPAD() :  USED TO CHANGE THE DATA AND AFTER RETRIEVE IT 
---------
SYN : LPAD(str,leng,lpad_str);
ex; 
SELECT LPAD('MYSQL',7,'&&'); // output is &&MYSQL
SELECT LPAD('MYSQL',9,'AA'); //  AAAAMYSQL ,TOTAL 9 CHARACTETRS
SELECT LPAD(first_name,15,'*') from employee_table; // first_name should have strt with "*". with length 15

RPAD() :
---------
SYN : RPAD(str,len,lpad_str);
EX: 
SELECT RPAD(first_name,15,'*') from employee_table; // gets output as * from ending name
SELECT RPAD(LPAD('MYSQL IS EASY',16,'*'),19,'*'); // TO GET OUTPUT AS ***MY SQL IS EASY***

SOUNDEX ():  USED TO FIND THE HOMOPHONES IN TABLE ex : kelly,kiellie,fair,fare..., 
----------					  ----	
SYNTAX : SOUNDEX(str);
ex : 
SELECT SOUNDEX(first_name) from employee_table; // output we get as this type K400,M500,Z600,...
SELECT SOUNDEX('DAM');
SELECT SOUNDEX('DAMN');     /// THIS BOTH HAVE SAME SOUND ,,,D500
SELECT first_name FROM employee_table having soundex(first_name)=soundex('kelli'); 



***NUMERIC FUNCTIONS : ***
*****************************
-ROUND()  : USED to round the value
ex :
SELECT ROUND(54.3436,2); // HERE we get the o.p as 54.34
SELECT ROUND(54.3436); // we get o.p as 54 if we dont give any decimal values
SELECT ROUND(54.3436,0); // " "           "	"	"	"	"
SELECT ROUND(54.3436,3); // output 54.344
SELECT ROUND(566.3436,-1); // 570
SELECT ROUND(533.3436,-2); //500
SELECT round(553.3556,2); //553.36

- TRUNCATE() :  TRUNCATE MEANS USED TO JUST REMOVE THE DATA NO MORE ROUNDOFFS  
---------------
note: decimal value is not optional must give value
****
 similar syntax to round
ex : 
SELECT TRUNCATE(553.3556,2); //553.35 here it doesnt done any roundoffs it just removed the numbers
SELECT truncate(553.3556); // error decimal value must be given
select truncate(456.56,-1); // 450 it doesnt roundoffs and it just removes


MOD() :  USED TO GET THE REMAINDER VALUE,
********
SYN : MOD(num1,num2);
ex ;
SELECT MOD(241,2); // GET OUTPT AS 1
SELECT first_name,emp_id from employee_table WHERE mod(emp_id,2)=0; // get output from the table where employee id is having even numbers 
SELECT first_name,emp_id from employee_table WHERE mod(emp_id,2)!=0; // odd emp_id


CEIL() : gets the greatest or equalto value to that value what we have given.
*********
SYN : CEIL(number);
ex ;
SELECT CEIL(2.88); // 3
SELECT CEIL(2.88); //-1
SELECT CEIL(2); // 2 
SELECT ceil(salary+salary*23/100) from employee_table; // salary increased by 23% and showing in the integer format.
 

FLOOR() : OPPOSITE TO CEIL FUN IT GIVES LESS VALUE
**********
SYN : FLOOR(num);
ex ;
SELECT FLOOR(2.33) // 2
SELECT FLOOR(-2.33); // -3

POWER() :  TO MAKE POWERS AS SQUARES , CUBES ETC..,
*********
SYN : POWER(x,y);
ex ;
SELECT POWER(9,3);  // 729 CUBE OF 9POWER3
 
SQRT() : USED TO FIND SQUARE ROOT 
********
SYNT : FLOOR(num);
ex ;
SELECT SQRT(125); // 11.180...



***DATE AND TIME FUNCTIONS*** :
-------------------------------
1.CURRDATE() : used to find todyas date 
**************
syn : CURRDATE() :
EX ;
SELECT CURRDATE(); // 2025-06-23


2. NOW() : USED TO FIND PRESENT TIME.
**********
SYN : NOW()
EX ;
SELECT CURDATE(),NOW() // GIVE DAT AND TIME

3.DAYNAME : USED TO FIND DAY IN WEEK 
*************
SYN : DAYNAME();
EX ;
SELECT CURDATE(),NOW(),DAYNAME('2025-06-23'); // 
SELECT CURDATE(),NOW(),DAYNAME(NOW()); // ALSO SAME WITHOU PASSING/ DATE


4.MONTH() : USED TO FIND THE MONTH
***********
SYN : MONTH(date);
ex ;
SELECT MONTH(NOW());  // 6
 

5.YEAR() : USED TO FIND THE YEAR
********
SYN : YEAR(DATE);
EX ;
SELECT YEAR(NOW()); // 2025
ex ;
SELECT year(hire_date) from employee_table; // used to find the years in the table
SELECT first_name,YEAR(NOW())-YEAR(hire_date)from employee_table ; // uesed to find the experience of the employees
SELECT first_name,YEAR(NOW())-YEAR(hire_date)from employee_table where YEAR(NOW())-YEAR(hire_date)> 4 ; // who have working experience more than 4 years
SELECT DAYname(hire_date) from employee_table; // gets day name from hhire date 


6.DAY() ; USED TO EXTRACT DATE FROM THE Tables
**********
syn : DAY(date);
EX ;
SELECT DAY(hire_date) from employee_table; // GIVES DATE 



7.EXTRACT () : USED AS UNIVERSAL KEYWORD WHICH CAN EXTRACT DAY,YEAR,MONTH INSTEAD OF ABOVE FUNCTIONS,
*************
SYN : EXTRACT(VALUE FROM date);
ex ;
SELECT EXTRACT(day from hire_date) from employee_table;
SELECT EXTRACT(YEAR from hire_date) AS 'y', EXTRACT(MONTH from hire_date)as 'm', EXTRACT(DAY from hire_date) as 'd' from employee_table;

LAST_DAY(): USED TO FIND THE LAST DAY OF MONTH
*************
SYN : LAST_DAY(DATE);
EX ;
SELECT LAST_DAY(NOW()); // GIVES LAST DAY OF THE PRESENT MONTH


DATEDIFF() :
***********
EX ;
SELECT DATEDIFF('2025-06-16','2006-06-16'); // 6940
SELECT datediff(now(),hire_date) from employee_table; // gives no.of days employees worked
 

DATE_ADD() : USED TO ADD (1,2,3,...) DATES  TO THE GIVEN DATE
************
SYN : DATE_ADD(startdate,INTERVAL expr unit);
EX ;
 SELECT DATE_ADD('2020-12-31',INTERVAL 1 DAY); // it adds one day to it and gives  2021-01-01
SELECT DATE_ADD('2020-12-31',INTERVAL 1 month); // added one month  2021-01-31
SELECT DATE_ADD('2020-12-31',INTERVAL 1 year); // added one year 2021-12-31
SELECT DATE_ADD('2020-12-31 23:59:59',INTERVAL 1 second); // adding one second to that o.p: 2021-01-01 00:00:00
SELECT DATE_ADD('2020-12-31 23:59:59',INTERVAL '1:2'hour_minute); // adding 1 hour and 2min 
SELECT DATE_ADD('2020-12-31 23:59:59',INTERVAL '1:2'day_hour); // add 1 day and 2 hours
SELECT DATE_ADD('2020-01-01 23:59:59',INTERVAL '-1:2'day_hour); removing one day from thw date  



DATE_SUB(): REMOVE DATE 
************
SYN: DATE_SUB(start_date,INTERVAL expr unit)
ex ;
SELECT DATE_SUB('2018-12-31',INTERVAL 1 DAY); // removes one day 



***CONTROLL FLOW FUNCTIONS***:
******************************
 CASE(): 
SYNT: CASE value
WHEN value1 THEN result1
WHEN value2 THEN result2
..
[ELSE else_result]
END

ex;
SELECT first_name,									
case dept_id		
WHEN 20 THEN 'SALES'
WHEN 30 THEN 'EXE'
WHEN 40 THEN 'SHIPP'
WHEN 50 THEN 'MAR'
WHEN 70 THEN 'ACCOU'
ELSE 'IT'
END AS 'dept'
from employee_table;  

output :
hamara	ACCOU
kellie	ACCOU
kelly	IT
kenichi	SALES
mike	MAR
motu	MAR
ninja	IT
shinchan	IT
tom	SALES


EX : WITHOUT USING CASE VALUE: 
SELECT first_name,
CASE
when dept_id=20 THEN 'RAW'
WHEN dept_id=30 THEN 'KILLER'
WHEN dept_id IN(40,50) THEN 'AGENT'
WHEN dept_id>50 THEN 'SMUGGLER'
ELSE 'N/A'
END AS 'DEPT'
FROM employee_table;

O.P : 
kelly	SMUGGLER
mike	AGENT
ninja	SMUGGLER
hamara	SMUGGLER
shinchan	SMUGGLER
motu	AGENT
kenichi	RAW
tom	RAW
kellie	SMUGGLER


EX : IF SALARY>80K THEN HIGHEST OR ELSE LOWEST 
SELECT first_name,salary,
case 
WHEN salary>80000 THEN 'highest salary'
when salary<80000 THEN 'lowest salary'
else 'skip'
END AS 'SALAAR'
from employee_table;

O.P : 
kelly	190000	highest salary
mike	78000	lowest salary
ninja	66000	lowest salary
hamara	67000	lowest salary
shinchan 71000	lowest salary
motu	69000	lowest salary
kenichi	50000	lowest salary
tom	98000	highest salary
kellie	89000	highest salary

IF():
******
SYN : IF(expr,if_true,if_false);
ex ;
SELECT first_name,if(salary>80000,'highest salary','lowest salary') from employee_table; // gives same answer in above example
o.p :
kelly	highest salary
mike	lowest salary
ninja	lowest salary
hamara	lowest salary
shinchan lowest salary
motu	lowest salary
kenichi	lowest salary
tom	highest salary
kellie	highest salary

ex : year of having old employee or new employee
SELECT first_name, if (year(hire_date)>2020,"new","old") from employee_table;//
o.p :
kelly	new
mike	new
ninja	new
hamara	old
shinchan old
motu	old
kenichi	new
tom	old
kellie	old


IFNULL :
********
SYN : IFNULL(exp1,exp2)
note: if exp1 is not null then give exp1
	if exp1 is null then give exp2
ex;
1.SELECT IFNULL(email,'no value enter') as 'ifnull' from employee_table;//


NULLIF(): gives o.p as null value
*********
syn :
NULLIF(EXP1,EXP2);

ex; A QUERY TO GIVE O.P AS NULL FOR PARTICULAR NAME 

select email,first_name,
CASE when email='nick@gmail.com' then NULL 
ELSE email
END AS 'EMAILS'
FROM employee_table;   /// RATHER THAN THIS WE CAN USE BELOW METHOD

** SELECT NULLIF(email,'nick@gmail.com') as 'em' from employee_table;

SELECT NULLIF('MYSQL','MYSQL'); // GIVES O.P AS NULL
SELECT NULLIF('MYSQL','MYSQL EASY'); // GIVES MYSQL


*** CONVERSION FUNCTION****:
****************************
CONVERT(): USED TO CONVERT THE DATA FROM ONE TYPE TO OTHER
*********
SYN:CONVERT(VALUE,TYPE);
EX;
 SELECT CONVERT (150,CHAR); // O.P 150 BUT BACKEND IT IS CHARACTER
 SELECT CONVERT(YEAR(hire_date),char) from employee_table; // year from hire date in character format
 select convert('12-12-12',time); // converted to time type data
select convert('14:12:14',date); // to date formate   o.p:2014-12-14
SELECT CONVERT('14-12-14',DATETIME); // CONVERTED TO DATE AND TIME
SELECT CONVERT('14-12-14 21-12-06',DATETIME); 
SELECT CONVERT('14-12-14 21-12-06',TIME); // GIVE ONLY TIME


CAST() : SAME AS CONVERT
********
SYN : CAST (VALUE AS DATATYPE)
EX ;
SELECT CAST(150 AS CHAR); // GIVES 150 ONLY



***AGGREGATE FUNCTIONS** :
***************************

MAX() :
*********
SELECT MAX(salary) from employee_table; // highest salary
SELECT MAX(salary+emp_id) from employee_table; // add emp id to salary


MIN() :
*******
SELECT MAX(salary+emp_id) from employee_table; // LOWEST SALARY
select min(hire_date) from employee_table; // who joined first in company



SUM() :
*********
select min(hire_date) from employee_table;



COUNT():
*********
select min( DISTINCT hire_date) from employee_table; // NO.OF EMPLOYEE WORKING IN COMAPNY 



AVERAGE() :
***********
SELECT AVG(salary) from employee_table;
select max(salary) , count(first_name)  from employee_table where dept_id=20; 


****GROUP BY CLAUSE**** :
*************************
SYN : GROUP BY coloumn_name;
ex;

SELECT dept_id,avg(salary) from employee_table GROUP BY dept_id; / gets the details from particular dept
SELECT dept_id,  from employee_table GROUP BY(dept_id); 
SELECT COUNT(emp_id),dept_id from employee_table GROUP BY dept_id; // no.of employees working in each dept
SELECT min(salary),dept_id from employee_table GROUP BY dept_id; // miin salary in each dept 
SELECT dept_id,sum(salary) from employee_table  where dept_id>20 GROUP BY (dept_id) ; // sum of salaries of esch dept where dept_id is > 20
SELECT count(dept_id),min(salary) from employee_table where dept_id>20 GROUP BY dept_id;
SELECT count(emp_id),year(hire_date) as 'YEAR'from employee_table GROUP BY year(hire_date); // no.of employee joined in each year
SELECT dept_id,count(*) from employee_table  group by dept_id order by dept_id desc; // in descending order here FIRST WE SHOULD WRITE GROUP AFTER ORDER CLAUSE 



*** HAVING *** :
****************

SELECT dept_id,count(emp_id) as 'HIGHEST'from employee_table GROUP BY dept_id order by HIGHEST desc LIMIT 1; // HIGHEST NO.OF WORKERS
SELECT dept_id,count(emp_id) as 'HIGHEST'from employee_table GROUP BY dept_id order by HIGHEST desc LIMIT 1 OFFSET 1; // 2ND HIGHEST NO .OF WORKERS 







USING STORES PROCEDURES:
USING TRIGGERS: automatically executes-->

--TRIGERS AND active data bases in DBMS
-------------------------------------------
TYPES OF TRIGGERS:
1.BEFORE 
2.AFTER 
3.INSTEAD OF

TRIGGERED EVENTS:
------------
1.INSERT  2.UPDATE  3.DELETE


TRIGGERS IN SQL
-----------------
SYNTAX:

CREATE TRIGGER trigger_name trigger_time

KEY FEATURES OF TRIGGERS :
Automatic execution
Event-Driven
Transitional Access


example for triggers:
--------
step1:
------
CREATE TABLE Employees1(
EmployeeID NUMBER PRIMARY KEY,
Name VARCHAR(50),
Salary NUMBER
);

step3:
-----
CORRECT TRIGGER CODE:
CREATE OR REPLACE TRIGGER AfterSalaryUpdate
After UPDATEOF Salary ON Employees1
FOR EACH ROW 
BEGIN 
IF : OLD.Salary !=NEW.Salary THEN 
INSERT INTO AuditLog(EmployeeID,Olds

STEP4:
INSER INTO Employees1



_____________________________
Active database:
******+******
KEY BFEATURES :

EVENT CONDITION ACTIVE RULES:
REACTIVE BEHAVIOUR 
FLEXIBILITY


________________________++++++____________+++_____+++++___----=====

with the help of determine the value of y
TABLE:
sid    sname   zipcode  cityname  state
------------------------------------------
s001	 aarav   110001	New Delhi  Delhi
s002	priyanka  40001   Mumbai     Maharashtra
s003	Rohit     7000001 kolkata    westbengal
s004
s005
s006   lakshmi  500001  Hyd   	Telangana

reasoning about functional dependency :
1.trival dependency  X->Y 
2.full functional
3.Transitive dependency
4.closure




























































