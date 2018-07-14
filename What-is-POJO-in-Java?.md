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
void setRollno(int rollno)
{
this. Rollno= rollno;
}
void setName (int name)
{
this. name = name;
}
String getName()
{
return name;
}
String getRollno ()
{
return rollno;
}
}
