JDBC Overview
What is a JDBC
JDBC stands for Java Database Connectivity, which is a
standard Java API for database-independent connectivity
between the Java programming language and a wide range
of databases.
The JDBC API supports both two-tier and three-tier processing
models for database access but in general, JDBC Architecture
consists of two layers −
§ JDBC API: This provides the application-to-JDBC Manager
connection.
§ JDBC Driver API: This supports the JDBC Manager-to-Driver
Connection.
SQL Commands we will use
§ Create
§ Drop
§ Insert
§ Select
JDBC Code
Database Connections
¨ Import JDBC Packages: Add import statements to
your Java program to import required classes in
your Java code.
¨ Database URL Formulation: This is to create a
properly formatted address that points to the
database to which you wish to connect.
¨ Create Connection Object: Finally, code a call to
the DriverManagerobject's getConnection( ) method
to establish actual database connection.
Statement Object
¨ boolean execute (String SQL): Returns a boolean value of
true if a ResultSet object can be retrieved; otherwise, it
returns false. Use this method to execute SQL DDL
statements or when you need to use truly dynamic SQL.
¨ int executeUpdate (String SQL): Returns the number of rows
affected by the execution of the SQL statement. Use this
method to execute SQL statements for which you expect to
get a number of rows affected - for example, an INSERT,
UPDATE, or DELETE statement.
¨ ResultSet executeQuery (String SQL): Returns a ResultSet
object. Use this method when you expect to get a result set,
as you would with a SELECT statement.
Result Sets
The SELECT statement is the standard way to select rows
from a database and view them in a result set. The
java.sql.ResultSet interface represents the result set of a
database query.
¨ Navigational methods: Used to move the cursor around.
¨ Get methods: Used to view the data in the columns of the
current row being pointed by the cursor.
¨ Update methods: Used to update the data in the columns of
the current row. The updates can then be updated in the
underlying database as well.
Open a Connection
static final String DB_URL =
"jdbc:derby:CoffeeDB;"
// Create a connection to the database.
Connection conn =
DriverManager.getConnection(DB_URL);
// Database credentials
static final String USER = "username";
static final String PASS = "password";
Open a Connection
try{
//Open a connection
conn =
DriverManager.getConnection(DB_URL,
USER,PASS);
Execute a query
stmt = conn.createStatement();
String sql;
sql = "SELECT ProdNum, Description,
Price FROM Coffee";
ResultSet rs = stmt.executeQuery(sql);
Extract data from result set
while(rs.next()){
//Retrieve by column name
String id = rs.getString("ProdNum");
double price = rs.getDouble("Price");
String description =
rs.getString("Description");
//Display values
System.out.print("ID: " + id.trim());
System.out.print(", Price: " + price);
System.out.println(", Desc: " +
description);
}
Clean-up environment
rs.close();
stmt.close();
conn.close();
DAO – DATA ACCESS OBJECT
What is a DAO?
Data Access Object Pattern or DAO pattern is used to separate
low level data accessing API or operations from high level
business services.
§ Data Access Object Interface - This interface defines the
standard operations to be performed on a model object(s).
§ Data Access Object concrete class - This class implements
above interface. This class is responsible to get data from a
data source which can be database / xml or any other
storage mechanism.
§ Model Object or Value Object - This object is simple POJO
containing get/set methods to store data retrieved using DAO
class.
DAO – DATA ACCESS OBJECT
Value Object (BEAN)
public class Student {
private String name;
private int rollNo;
Student(String name, int rollNo){
this.name = name;
this.rollNo = rollNo;
}
public String getName() {
return name;
}
public void setName(String name) {
this.name = name;
}
public int getRollNo() {
return rollNo;
}
public void setRollNo(int rollNo) {
this.rollNo = rollNo;
}
}
DAO – DATA ACCESS OBJECT
Data Access Object Interface
import java.util.List;
public interface StudentDao {
public List<Student> getAllStudents();
public Student getStudent(int rollNo);
public void updateStudent(Student student);
public void deleteStudent(Student student);
}
DAO – DATA ACCESS OBJECT
Concrete class implementing Interface
import java.util.ArrayList;
import java.util.List;
public class StudentDaoImpl implements StudentDao {
//list is working as a database
List<Student> students;
public StudentDaoImpl(){
students = new ArrayList<Student>();
Student student1 = new Student("Robert",0);
Student student2 = new Student("John",1);
students.add(student1);
students.add(student2);
}
DAO – DATA ACCESS OBJECT
Concrete class implementing Interface – (CONTINUED)
@Override
public void deleteStudent(Student student) {
students.remove(student.getRollNo());
System.out.println("Student: Roll No " + student.getRollNo() +
", deleted from database");
}
@Override
public List<Student> getAllStudents() {
return students;
}
@Override
public Student getStudent(int rollNo) {
return students.get(rollNo);
}
@Override
public void updateStudent(Student student) {
students.get(student.getRollNo()).setName(student.getName());
System.out.println("Student: Roll No " + student.getRollNo() +
", updated in the database");
}
}
Demonstrate Usage
public class DaoPatternDemo {
public static void main(String[] args) {
StudentDao studentDao = new StudentDaoImpl();
for (Student student : studentDao.getAllStudents()) {
System.out.println("Student: " + student.getRollNo() +
" " + student.getName() + " ]");
}
Student student = studentDao.getAllStudents().get(0);
student.setName("Michael");
studentDao.updateStudent(student);
studentDao.getStudent(0);
System.out.println("Student: " + student.getRollNo() + " " +
student.getName() + " ]")
}
}
