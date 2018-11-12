A technology that helps
software developers
create dynamically
generated web pages
based on HTML, XML, or
other document types.
Released in 1999 by Sun
Microsystems, JSP is similar
to PHP and ASP, but it uses
the Java programming
language.
JavaServer Pages (JSP)
Architecturally, JSP may be viewed as a highlevel
abstraction of Java servlets. JSPs are
translated into servlets at runtime, therefore JSP is a
Servlet; each JSP servlet is cached and re-used until
the original JSP is modified.
JavaServer Pages (JSP)
Servlet – Static Hello World
PrintWriter writer = response.getWriter();
writer.append("<!DOCTYPE html>\r\n")
.append("<html>\r\n")
.append(" <head>\r\n")
.append(" <title>Hello World</title>\r\n")
.append(" </head>\r\n")
.append(" <body>\r\n")
.append(" Hello, World!\r\n")
.append(" </body>\r\n");
.append("</html>\r\n");
JavaServer Pages (JSP)
JSP – Static Hello World
<!DOCTYPE html>
<html>
<head>
<title>Hello World Application</title>
</head>
<body>
Hello, World!
</body>
</html>
JavaServer Pages (JSP)
Syntactic sugar
In computer science, syntactic sugar is syntax within a
programming language that is designed to make things easier to
read or to express. It makes the language "sweeter" for human
use: things can be expressed more clearly, more concisely, or in
an alternative style that some may prefer.
Examples:
§ a += b is equivalent to a = a + b
§ Java code is turned into bytecode
JSP – What really happens
When the jsp file is requested from
the address line in the browser:
§ The JSP document is interpreted
by the compiler which translates
it to Java code Servlet.
§ The new Java document is
compiled into bytecode and then
into machine code.
§ The JSP-turned-Servlet responds
to requests like any other
Servlet.
Delimiters for scripting functions.
<%@ this is a directive %>
<%! This is a declaration %>
<% this is a scriptlet %>
<%= this is an expression %>
Directive
Provides control over how the JSP document is translated, rendered, and
transmitted to the client.
<%@ this is a directive %>
Changing Page Properties
§ pageEncoding
contentType="text/html;charset=UTF-8" -orcontentType="text/html"
pageEncoding="UTF-8"
§ session
Boolean value set to true or false – Sessions will be covered later
§ isELIgnored
Boolean value set to true or false – EL (Expression Language) will be covered
later
Directive - Changing Page Properties (Continued)
§ buffer -and- autoFlush
These attributes are closely related, and their defaults are “8kb” and true,
respectively. They buffered and sent in batches.
§ errorPage
Identifies JSP to forward to when an error occurs.
§ isErrorPage
Indicates that this JSP is serving as an error page (by default, it is false).
§ buffer -and- autoFlush
These attributes are closely related, and their defaults are “8kb” and true,
respectively. They buffered and sent in batches.
§ isThreadSafe
Defaults to true. Instructs the container that the JSP can safely serve multiple
requests simultaneously. If changed to false, the container only serves requests to
this JSP one-by-one. Do not change this.
Directive
Including Other JSPs
<%@ include file="/path/to/some/file.jsp" %>
This directive statically includes the contents of another jsp file. Changes to
that included jsp file will only be realized when the including jsp is recompiled.
This enhances performance over the following option.
<jsp:include page="/path/to/some/page.jsp" />
This directive dynamically includes the contents of another jsp file. 
Directive
Including Tag Libraries
<%@ taglib uri="http://java.sun.com/jsp/jstl/core" prefix="c" %>
Tag libraries will be discussed later.
<jsp:include page="/path/to/some/page.jsp" />
Implicit Variables
Objects that are created by JSP Engine during translation phase
(while translating the JSP document to a Servlet).
out javax.servlet.jsp.JspWriter
request javax.servlet.http.HttpServletRequest
response javax.servlet.http.HttpServletResponse
session javax.servlet.http.HttpSession
application javax.servlet.ServletContext
exception javax.servlet.jsp.JspException
page java.lang.Object
pageContext javax.servlet.jsp.PageContext
config javax.servlet.ServletConfig
Implicit Variables – (Continued)
Out: For writing content to the client (browser).
<%
out.print("AAA");
%>
Implicit Variables – (Continued)
§ Request: Access data entered in one JSP document by a JSP
document that is called by that document.
<form action="sample.jsp">
Data #1: <input type="text" name="d1" /> <br>
Data #2: <input type="text" name="d2" /> <br>
<input type="submit" value="Sample"/>
</form>
sample.jsp
<%
String data1=request.getParameter("d1");
String data2=request.getParameter("d2");
out.print("D1: " + data1 + " D2: " + data2);
%>
Implicit Variables – (Continued)
§ Response: Modifies or delays the response which is being sent to the client
(browser).
§ void sendRedirect(String address)
Redirects control to a new JSP page.
§ void sendError(int status_code, String message)
Sends an error response with a code and an error message
§ void setStatus(int statuscode)
Used to set the HTTP status to a specific value. 
Expression tag
Evaluates the expression between the tags, converts the result into String and
sends the result back to the client through the response object.
<%= Expression %>
<%
int a=5;
int b=7;
String val="AbCdEfGhIjKl";
%>
<%= val.substring(a,b) + (a+b)%> fG12
Declaration tag
Evaluates the expression between the tags, converts the result into String and
sends the result back to the client through the response object.
<%= Expression %>
<%
int a=5;
int b=7;
String val="AbCdEfGhIjKl";
%>
<%= val.substring(a,b) + (a+b)%> fG12
MVC
Model–view–controller is
an architectural pattern
commonly used for
developing user
interfaces that divides an
application into three
interconnected parts.
MVC
Components
§ The model is the central component of the pattern. It is
the application's dynamic data structure, independent
of the user interface. It directly manages the data, logic
and rules of the application.
§ A view can be any output representation of
information, such as a chart or a diagram. Multiple
views of the same information are possible, such as a
bar chart for management and a tabular view for
accountants.
§ The third part or section, the controller, accepts input
and converts it to commands for the model or view.
Interactions
In addition to dividing the application into three kinds of
components, the model–view–controller design defines the
interactions between them.
§ The model is responsible for managing the data of the
application. It receives user input from the controller.
§ The view means presentation of the model in a
particular format.
§ The controller responds to the user input and performs
interactions on the data model objects. The controller
receives the input, optionally validates it and then
passes the input to the model.
JavaBeans
What is a JavaBean
A Java class written according to the JavaBeans API
specifications.
§ It provides a default, no-argument constructor.
§ It should be serializable and that which can implement
the Serializable interface.
§ It may have a number of properties which can be read
or written.
§ It may have a number of "getter" and "setter" methods
for the properties.
JavaBeans
JavaBean Properties
getPropertyName() Also called an accessor.
setPropertyName() Also called a mutator.
JavaBeans
Serializable
… implements java.io.Serializable
A mechanism of converting the state of an object into a
byte stream to persist the object. Deserialization is the
reverse process where the byte stream is used to
recreate the actual Java
object in memory.
HTTP cookie or Cookie
A small piece of data sent from a website and stored on
the user's computer by the user's web browser while the
user is browsing. Cookies were designed to be a reliable
mechanism for websites to remember stateful information
(such as items added in the shopping cart in an online
store) or to record the user's browsing activity (including
clicking particular buttons, logging in, or recording which
pages were visited in the past). They can also be used to
remember arbitrary pieces of information that the user
previously entered into form fields such as names,
addresses, passwords, and credit card numbers.
HTTP cookie or Cookie - Types
§ Session cookie
A transient cookie or non-persistent cookie, exists only in temporary memory while the
user navigates the website. Web browsers normally delete session cookies when the user
closes the browser. Unlike other cookies, session cookies do not have an expiration date
assigned to them, which is how the browser knows to treat them as session cookies.
§ Persistent cookie
Instead of expiring when the web browser is closed as session cookies do, a persistent
cookie expires at a specific date or after a specific length of time. For the cookie's entire
lifespan, its information will be transmitted to the server every time the user visits the
website that it belongs to.
§ Secure cookie
Can only be transmitted over an encrypted connection.
§ Session cookie
Cookies were originally introduced to provide a way for users to record items they want to
purchase as they navigate throughout a website (a virtual "shopping cart" or "shopping
basket"). Today, however, the contents of a user's shopping cart are usually stored in a
database on the server, rather than in a cookie on the client. To keep track of which user is
assigned to which shopping cart, the server sends a cookie to the client that contains a unique
session identifier (typically, a long string of random letters and numbers). Because cookies are
sent to the server with every request the client makes, that session identifier will be sent back
to the server every time the user visits a new page on the website, which lets the server know
which shopping cart to display to the user.
Another popular use of cookies is for logging into websites. When the user visits a website's
login page, the web server typically sends the client a cookie containing a unique session
identifier. When the user successfully logs in, the server remembers that that particular session
identifier has been authenticated and grants the user access to its services.
HTTP cookie or Cookie - Uses
§ Tracking
Tracking cookies are used to track users' web browsing habits. This can also be done to
some extent by using the IP address of the computer requesting the page or the referer
field of the HTTP request header, but cookies allow for greater precision. This can be
demonstrated as follows:
1. If the user requests a page of the site, but the request contains no cookie, the server
presumes that this is the first page visited by the user. So the server creates a unique
identifier (typically a string of random letters and numbers) and sends it as a cookie
back to the browser together with the requested page.
2. From this point on, the cookie will automatically be sent by the browser to the server
every time a new page from the site is requested. The server not only sends the
page as usual but also stores the URL of the requested page, the date/time of the
request, and the cookie in a log file.
Setting a cookie
Cookies are set using the Set-Cookie HTTP header, sent in an HTTP response
from the web server.
1. The browser sends its first request for the homepage of
the www.example.org.
2. The server responds with two Set-Cookie headers:
GET /index.html HTTP/1.1 Host:
www.example.org
…
HTTP/1.0 200 OK
Content-type: text/html
Set-Cookie: theme=light
Set-Cookie: sessionToken=abc123; Expires=Wed, 09 Jun 2021
10:18:14 GMT
Setting a cookie
3. Next, the browser sends another request to visit the spec.html page on the
website. This request contains a Cookie HTTP header, which contains the
two cookies that the server instructed the browser to set:
GET /spec.html HTTP/1.1
Host: www.example.org
Cookie: theme=light; sessionToken=abc123
Setting a cookie with JSP
1. Create a Cookie object
Call the Cookie constructor with a cookie name and a cookie value, both of which are
strings. Neither the name nor the value should contain white space or any of the
following characters:
[ ] ( ) = , " / ? @ : ;
2. Setting the maximum age
You use setMaxAge to specify how long (in seconds) the cookie should be valid.
3. Sending the Cookie into the HTTP response headers
You use response.addCookie to add cookies in the HTTP response header as follows
Cookie cookie = new Cookie("key","value");
cookie.setMaxAge(60*60*24);
response.addCookie(cookie);
index.jsp
<html>
<body>
<form action = "cart.jsp" method = "GET">
Item: <input type = "text" name = "items">
<input type = "submit" value = "Submit" />
</form>
</body>
</html>
cart.jsp
<%
Cookie items = new Cookie("items", request.getParameter("items"));
items.setMaxAge(60*60*24);
response.addCookie( items );
%>
<html>
<head>
<title>Setting Cookies</title>
</head>
<body>
<h1>Setting Cookies</h1>
<p><b>Items:</b>
<%= request.getParameter("items")%>
</p>
<a href="bill.jsp">Bill</a>
</body>
</html>
bill.jsp
<html>
<head><title>Bill</title></head>
<body><h1>Bill</h1>
<%
Cookie cookie = null;
Cookie[] cookies = null;
cookies = request.getCookies();
if( cookies != null ) {
out.println("<h2> Found Cookies Name and Value</h2>");
for (int i = 0; i < cookies.length; i++) {
cookie = cookies[i];
out.print("Name : " + cookie.getName( ) + ", ");
out.print("Value: " + cookie.getValue( )+" <br/>");
}
} else {
out.println("<h2>No cookies founds</h2>");
}
%>
</body>
</html>
Storing the state of an object in a Cookie
Customize the toString() method.
public class TheObject {
...
public String toString(){
String theState;
state=item+","+price+","+qty;
return state;
}
}
Session Tracking
HTTP is a "stateless" protocol.
The metaphor is not:
Water in a pipe
But rather:
Individual postcards that only have a little
evidence that they came form the same place
Techniques for tracking a session
§ Cookies
A webserver can assign a unique session ID as a cookie to each web client
and for subsequent requests from the client they can be recognized using
the received cookie.
§ Hidden Form Fields
A request includes a hidden HTML form field along with a unique session id.
§ URL Rewriting
Appending session identification to the end of each.
The session Object
JSP makes use of the servlet provided HttpSession Interface. This
interface provides a way to identify a user across.
§ a one page request or
§ visit to a website or
§ store information about that user
By default, JSPs have session tracking enabled and a new
HttpSession object is instantiated for each new client
automatically.
The session Object
To disable session tracking use the following code
Setting Session Attributes
This code must be in the jsp file that is accessed first.
Accessing Session Attributes
if (session.isNew() ){
userID = new String("ABCD");
session.setAttribute(userIDKey, userID);
}
<tr>
<td>User ID</td>
<td>
<% out.print((String)session.getAttribute(userIDKey)); %>
</td></tr>
<%@ page import = "java.io.*,java.util.*" %>
<%
Date createTime = new Date(session.getCreationTime());
Date lastAccessTime = new
Date(session.getLastAccessedTime());
String title = "Welcome Back to my website";
String userIDKey = new String("userID");
String userID;
if (session.isNew() ){
userID = new String("ABCD");
session.setAttribute(userIDKey, userID);
}
%>
<html>
<head><title>Session Tracking</title></head>
<body>
<h1>Session Tracking</h1>
<table border = "1" align = "center">
<tr bgcolor = "#d3d3d3"><th>Info</th><th>Value</th></tr>
<tr><td>id</td>
<td><% out.print( session.getId()); %></td></tr>
<tr><td>Creation Time</td>
<td><% out.print(createTime); %></td></tr>
<tr><td>Time of Last Access</td>
<td><% out.print(lastAccessTime); %></td></tr>
<tr><td>User ID</td>
<td>
<% out.print((String)session.getAttribute(userIDKey)); %>
</td></tr>
</table>
</body>
</html>
Page Redirecting
<%@ page import = "java.io.*,java.util.*" %>
<html>
<head>
<title>Page Redirection</title>
</head>
<body>
<center>
<h1>Page Redirection</h1>
</center>
<%
// New location to be redirected
String site = new String("http://google.com");
response.setStatus(response.SC_MOVED_TEMPORARILY);
response.setHeader("Location", site);
%>
</body>
</html>
What is EL?
§ We use Scriptlets and JSP expressions to retrieve
attributes and parameters in JSP with java code for
the View.
§ For web designers, java code is hard to understand
and that’s why JSP Specs 2.0 introduced Expression
Language (EL) through which we can get attributes
and parameters easily using HTML like tags.
§ Expression language syntax is ${name} and we
will see how we can use them in JSP code.
JSP EL Implicit Objects
IMPLICIT OBJECTS DESCRIPTION
pageScope A map that contains the attributes set with page scope.
requestScope Used to get the attribute value with request scope.
sessionScope Used to get the attribute value with session scope.
applicationScope Used to get the attributes value from application scope.
param Used to get the request parameter value, returns a single value
paramValues Used to get the request param values in an array, useful when request
parameter contain multiple values.
header Used to get request header information.
headerValues Used to get header values in an array.
cookie Used to get the cookie value in the JSP
initParam Used to get the context init params, we can’t use it for servlet init params
pageContext Same as JSP implicit pageContext object, used to get the request, session
references etc. example usage is getting request HTTP Method name.
JSP EL Operators
1. EL Property Access Operator or Dot (.) Operator
JSP EL Dot operator is used to get the attribute values.
${firstObj.secondObj}
In above expression, firstObj can be EL implicit object or an
attribute in page, request, session or application scope. For
example,
${requestScope.employee.address}
Note that except the last part of the EL, all the objects should be
either Map or Java Bean, so in above example requestScope is a
Map and employee should be a Java Bean or Map. If scope is
not provided, the JSP EL looks into page, request, session and
application scope to find the named attribute.
JSP EL Operators
2. JSP EL [] Operator or Collection Access Operator
[] operator is more powerful than dot operator. We can use it to get data from
Lists and Arrays too.
Some examples;
${myList[1]} and ${myList["1"]} are same, we can provide List or
Array index as String literal also.
${myMap[expr]} – if the parameter inside [] is not String, it’s evaluated as an
EL.
${myMap[myList[1]]} – [] can be nested.
${requestScope["foo.bar"]} – we can’t use dot operator when
attribute names have dots.
JSP EL Operators
3. JSP EL Arithmetic Operators
Arithmetic operators are provided for simple calculations in EL expressions.
They are +, -,
*
, / or div, % or mod.
4. JSP EL Logical Operators
They are && (and), || (or) and ! (not).
5. JSP EL Relational Operators
They are == (eq), != (ne), < (lt), > (gt), <= (le) and >= (ge).
JSP EL Implicit Objects
JSP EL OPERATOR PRECEDENCE FROM HIGHEST TO LOWEST
[ ] .
() – Used to change the precedence of operators.
– (unary) not ! empty
* / div % mod
+ – (binary)
< > <= >= lt gt le ge
== != eq ne
&& and
|| or
? :
JSP EL Reserve Words
and or not eq
ne lt gt le
ge true false null
instanceof empty div,mod
JSP EL Operators
1. EL expressions are always within curly braces prefixed with $
sign, for example ${expr}
2. We can disable EL expression in JSP by setting JSP page
directive isELIgnored attribute value to TRUE.
3. JSP EL can be used to get attributes, header, cookies, init
params etc, but we can’t set the values.
4. JSP EL implicit objects are different from JSP implicit objects
except pageContext, don’t get confused.
5. JSP EL pageContext implicit object is provided to get
additional properties from request, response etc, for example
getting HTTP request method.
JSP EL Operators
6. JSP EL is NULL friendly, if given attribute is not found or
expression returns null, it doesn’t throw any exception. For
arithmetic operations, EL treats null as 0 and for logical
operations, EL treats null as false.
7. The [] operator is more powerful than dot operator because we
can access list and array data too, it can be nested and argument
to [] is evaluated when it’s not string literal.
8. If you are using Tomcat, the EL expressions are evaluated using
org.apache.jasper.runtime.PageContextImpl
.proprietaryEvaluate() method.
9. We can use EL functions to call method from a java class, more on
this in custom tags post in near future.
