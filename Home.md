Introduction:
SQLiteBuilder library simplifies the development of Android application to interact with the database. SQLiteBuilder is an open source, lightweight, ORM (Object Relational Mapping) tool.
An ORM tool simplifies the data creation, data manipulation and data access. It is a programming technique that maps the object to the data stored in the database.
Advantages:
•	SQLiteBuilder takes care of mapping Java classes to SQLite database.
•	Provides simple APIs for storing and retrieving Java objects directly to and from SQLite database
•	If there is change in the database or in any table, then you need to change the java Class properties only
•	Minimizes database access with smart fetching strategies.
•	Provides simple querying of data.
•	Automatic table creation: SQLiteBuilder Library provides the facility to create the tables of the database automatically. So there is no need to create tables in the SQLite database manually.
What is POJO in Java?
POJO means "Plain Old Java Object" ,which contains only private variables and corresponding getter and setter (Optional) methods is called POJO CLASS. simply it is normal java class. it does not contains business implimentations. it is specified for "object creation" and call with object.
Example :
class  Student{
public Student(int rollno, String name)
{
this. rollno= rollno;
this. name = name;
}

int rollno;
String name;
