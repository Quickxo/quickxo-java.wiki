## Getting started with Quickxo ##

light is fast !

Quickxo is light, the zip file downloaded from Github weights less 
than 20 Kb without SQLite driver and database. Once decompressed, you can rename "quickxo-java-master"
to **quickxo-java**, import it in Eclipse, export it as a WAR file and place it at 
the root server directory (webapps for Tomcat).

***

## Database configuration ##

Quickxo uses JDBC and the SQLiteJDBC package. 
By default, Quickxo is configured to connect to a Sqlite database named **Northwind.db** 
stored in the **WEB-INF/db** folder. 
Database are often implemented as datasources in Java EE, so the user has to
configure it before running the website. 
When typing the URL `http://localhost/WebsiteName`, the **Db** class will compute the website absolute path
on the server and open a connection with Northwind.db. A full MVC website will be up and running !

To set your own database parameters, open the file **Db.java** in the 
**src/com/quickxo/models** folder. The **getInstance** function needs to be edited
according to your database parameters.

```
public static function getInstance() {
...
	instance = DriverManager.getConnection("jdbc:mysql://hostname:port/dbname","username", "password");
...

}
```

The MySQL JDBC driver (mysql-connector-java-{version}-bin.jar) should be put at the same place tahn the SQLite one, in 
the **WEB-INF/db** folder. 

***

## Adding a new Web page ##

to add a new page to the website, the procedure is straightforward 
and takes place in two easy steps. For example, to add the 
page "hello" to the site:

1. Create a copy of the default home page "homeView.jsp" in the 
folder **views** and rename the file in "helloView.jsp". Then, adapt 
the content to match "helloView" instead of "homeView". Its content becomes:

```
<%@ page language="java" contentType="text/html; charset=ISO-8859-1"
    pageEncoding="ISO-8859-1"%>
<!DOCTYPE html PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN" "http://www.w3.org/TR/html4/loose.dtd">
<html>
<head>
<meta http-equiv="Content-Type" content="text/html; charset=ISO-8859-1">
<title>Quickxo - Hello</title>
</head>
<body>
	<h2>Hello page !</h2>
</body>
</html>

``` 

The DOCTYPE of course may be modified at will, i.e for HTML 5: `<!DOCTYPE html>`.

2. Create a copy of the default home controller "HomeCommand.java" in the 
folder **commands** and rename the file in "HelloCommand.java", with the
first letter uppercase. Then, adapt the content to match "Hello" instead 
 of "Home". Its content becomes:
 
 ```
/**
 * 
 */
package com.quickxo.controllers.commands;

import java.io.IOException;
import javax.servlet.RequestDispatcher;
import javax.servlet.ServletException;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

public class HelloCommand implements Command {

	/* (non-Javadoc)
	 * @see com.quickxo.controllers.commands.Command#execute(javax.servlet.http.HttpServletRequest, javax.servlet.http.HttpServletResponse)
	 */
	@Override
	public void execute(HttpServletRequest request, HttpServletResponse response) {
		RequestDispatcher d = request.getRequestDispatcher("/helloView.jsp");
		
		try {
			d.forward(request,response);
		} catch (ServletException | IOException e) {
			e.printStackTrace();
		}
	}
} 

``` 

You've created a new MVC design pattern compliant webpage.

You can check the newly created webpage typing the following URL:

`http://localhost/WebsiteName/?command=hello`

Thats all !

***

## Additional information ##

Servers like Tomcat allow to configure DataSource 
in Tomcat Container with a JNDI (Java Naming and Directory Interface) Context. For example, connection pool in a web application deployed in a servlet container. 
Most of the popular servlet containers provide built-in support for DataSource through Resource configuration and JNDI context. This helps using DataSource connection 
pool with just few lines of configuration. Apache Tomcat provide three ways to configure DataSource in JNDI context.

**Application context.xml** – a context.xml file in META-INF directory. 

**Server context.xml** – This file is located in apache-tomcat/conf directory. 

**server.xml and context.xml** – there is a need to define a ResourceLink from 
context.xml file of server or application specific. 

These datasources do not rely then on the Db class to connect to the database.

