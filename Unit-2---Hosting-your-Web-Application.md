Servlets, filters, listeners
¨ JSPs (another type of servlet)
¨ Static content (images, CSS, JavaScript)
¨ Metadata information
¨ Library dependencies
Receive web (i.e., HTTP) requests
¤ In the case of a web application, request contains data submitted
from HTML forms
¨ Process the request (logic, data model, database, other
services)
¨ Respond with an HTTP response
¤ In the case of a web application, the response is HTML
¨ NOTE: servlets are singletons
¤ Q: How does a web server handle multiple simultaneous requests?
¤ A: Threads
¤ Therefore: DO NOT store state (instance data) which should not
be shared between requests
¨ Think of a JSPs as an executable HTML with code
¨ Embedded code can be Java (we’ll see this is pretty
ugly)
¨ Embedded code can also be tags from standard
tag libraries or custom tags
¨ JSPs are compiled at runtime by the web server
¤ First to Java
¤ Second to bytecode
¨ Basically, JSPs are another form of servlet
Web applications contain WEB-INF
¤ web.xml file which contains definitions of
n Servlets
n Filters
n Listeners
n Welcome pages
n Resources
n etc…
¤ WEB-INF also contains
n Compiled classes
n JAR files that your application requires
File / New Project…
¨ We will do it this way this week (no guarantees next
week)
Request/response
¨ HTTP Verbs
¤ GET
n Data can be sent on the same line as the URL
¤ POST
n Another way to request a response from the server
n Data is sent as part of the request message itself
¤ There are more which we will revisit with REST services
but these will suffice for now

¨ Everything in red after the question mark is the content
(aka parameters)
¨ Disadvantages
¤ Limited length to the URL
¤ Insecure
n User can see this data in the address bar
POST / HTTP/1.1
Host: foo.com
Content-Type: application/x-www-formurlencoded
Content-Length: 13
say=Hi&to=Mom
¨ Advantages
¤ Larger amounts of data (unlimited) can be sent
¤ Secure
Open web.xml and add servlet mapping
<servlet-mapping>
<servletname>FirstServlet</servlet-name>
<url-pattern>/first</url-pattern>
</servlet-mapping>
Create web/test.html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Title</title>
</head>
<body>
<form method="get" action="first">
<input type="text" name="param1"><br/>
<input type="submit" value="GET"/>
</form>
<form method="post" action="first">
<input type="text" name="param1"><br/>
<input type="submit" value="POST"/>
</form>
</body>
</html>
View Page Source if you want
¤ You should see your forms
¨ Enter data in first text box and click GET
¤ Should take you to an empty page but look at the address
bar!
¨ Hit the back button and do the same for POST
¤ Should take you to an empty page and look at the address
bar
Implement doGet and doPost
protected void doPost(HttpServletRequest request, HttpServletResponse
response) throws ServletException, IOException {
String html = "<html><body>Hi. I received param1=" +
request.getParameter("param1") +
" via POST</body><html>";
response.getOutputStream().println(html);
}
protected void doGet(HttpServletRequest request, HttpServletResponse
response) throws ServletException, IOException {
String html = "<html><body>Hi. I received param1=" +
request.getParameter("param1") +
" via GET</body><html>";
response.getOutputStream().println(html);
}
NOTE: When you makes changes you need to either redeploy
your application or restart the Glassfish server completely.
Do the following for the project for this week
1. Follow the remaining slides step by step to create a web
application
2. Copy your HTML pages from week 1 into the web folder
n Redploy and make sure you can open your web pages from the browser
3. Figure out how you can change the application context in the
browser URL
n Right now, it’s pretty ugly (e.g., FirstWebApp_war_exploded)
n There is an IntelliJ setting in the Run configuration
4. Commit and push all of your work to a ‘week2’ branch on
github.com
¨ You should be able to accomplish this all in class
¤ Make sure to do it in class since I’m sure you will run into
some issues and we can resolve them as they come up!
