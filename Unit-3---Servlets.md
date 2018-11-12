A Java class that is used to extend the capabilities of
servers that host applications accessed by means of a
request-response programming model. Although servlets
can respond to any type of request, they are commonly
used to extend the applications hosted by web servers.
Most of this semester we will focus on code that creates
Servlets not writing Servlets ourselves. (Mostly just this week)
Extend the class:
javax.servlet.http.HttpServlet;
Methods to Override
Method Servlet Method Purpose
GET doGet() Retrieves the resource at the specified url
HEAD doHead() Similar to GET, except only the header is returned
POST doPost() For Web Form submissions
PUT doPut() Stores the supplied entity at the url
DELETE doDelete() Deletes the resource identified by the url
OPTIONS doOptions() Returns which HTTP methods are allowed
TRACE doTrace() Used for diagnostics
import javax.servlet.ServletException;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;
import java.io.IOException;
import java.io.PrintWriter;
@Override
protected void doGet(HttpServletRequest request, HttpServletResponse response)
throws ServletException, IOException {
String user = request.getParameter("user");
if(user == null) user = Servlet.DEFAULT_USER;
response.setContentType("text/html");
response.setCharacterEncoding("UTF-8");
PrintWriter writer = response.getWriter();
writer.append("<!DOCTYPE html>\r\n")
.append("<html><head><title>Hello User</title></head>\r\n")
.append(" <body>\r\n")
.append(" Hello, ").append(user).append("!<br/><br/>\r\n")
.append(" <form action=\"greeting\" method=\"POST\">\r\n")
.append(" Enter your name:<br/>\r\n")
.append(" <input type=\"text\" name=\"user\"/><br/>\r\n")
.append(" <input type=\"submit\" value=\"Submit\"/>\r\n")
.append(" </form>\r\n")
.append(" </body></html>\r\n");
public class Servlet extends HttpServlet {
@Override
protected void doPost(HttpServletRequest request, HttpServletResponse response)
throws ServletException, IOException
{
this.doGet(request, response);
}
@Override
protected void doGet(HttpServletRequest request, HttpServletResponse response)
throws ServletException, IOException {
PrintWriter writer = response.getWriter();
writer.append("This is text!");
}
@Override
public void init() throws ServletException
{
System.out.println("Servlet " + this.getServletName() + " has started.");
}
@Override
public void destroy()
{
System.out.println("Servlet " + this.getServletName() + " has stopped.");
@WebServlet(name = "Servlet",
urlPatterns = {"/greeting", "/salutation","/wazzup"},
initParameters = {
@webInitParam(name = "user", value = "Bob")
@webInitParam(name = "company", value = "Inc.")
}
)
web.xml
<servlet>
<servlet-name>AddressLabel</servlet-name>
<servlet-class>edu.wctc.first.AddressLabel</servlet-class>
</servlet>
<servlet-mapping>
<servlet-name>AddressLabel</servlet-name>
<url-pattern>/address</url-pattern>
</servlet-mapping>
Form Data
<html>
<body>
<form action = "address" method = "GET">
First Name: <input type = "text" name = "fname">
<br />
Last Name: <input type = "text" name = "lname" />
<input type = "submit" value = "Submit" />
</form>
</body>
</html>
Form Data
public void doGet(HttpServletRequest request,
HttpServletResponse response)
throws ServletException, IOException {
response.setContentType("text/html");
PrintWriter out = response.getWriter();
String name = request.getParameter("fname");
String last = request.getParameter("lname");
out.println("<html><body>" + name + " " + last);
out.println("</body></html>");
Class Declaration (What is a Servlet?)
public class SimpleServlet extends HttpServlet
doGet vs. doPost
Request and Response Objects
protected void doGet(HttpServletRequest request,
HttpServletResponse response) throws
ServletException, IOException {
HttpServletResponse
Referencing the HttpServletResponse Writer
PrintWriter out = response.getWriter();
String docType = "<!DOCTYPE html>\n";
out.println(docType + "<html>\n);
Setting HttpServletResponse Content type
response.setContentType("text/html");
Request
HttpServletRequest request
http://site.com/simple?full_name=Bob&toppings=Olives&toppings=
Anchovies&toppings=Mango
Accessing HttpServletRequest parameters
String fullName = request.getParameter("full_name");
Accessing multiple values from a parameter (Checkbox)
String[] paramValues =
request.getParameterValues("toppings");
List of HttpServletRequest parameter names
Enumeration paramNames = request.getParameterNames();
Request
HttpServletRequest request
Dealing with unknown parameter names
List of HttpServletRequest parameter names
Enumeration paramNames = request.getParameterNames();
Working through the parameter name list
while(paramNames.hasMoreElements()) {
String paramName = (String)paramNames.nextElement();

