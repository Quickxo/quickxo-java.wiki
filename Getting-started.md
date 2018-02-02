## Getting started with Quickxo ##

light is fast !

Quickxo is light, the zip file downloaded from Github weights less 
than 20 Kb without SQLite driver and database. Once decompressed, you can rename "quickxo-java-master"
to **quickxo-java**, import it in Eclipse, export it as a WAR file and place the resulting folder at 
the root server directory (webapps for Tomcat).

***

## Database configuration ##

Quickxo uses JDBC and the SQLiteJDBC package. 
By default, Quickxo is configured to connect to a Sqlite database named **dbName**. 
When typing the URL `http://localhost/WebsiteName`, a blank "dbName" file will be created 
automatically (the sqlite database) in the **models** folder if a database is required 
and a full MVC website will be up and running !

To set your own database parameters, open the file **Db.java** in the 
**src/com/quickxo/models** folder. The **getInstance** function needs to be edited
according to your database parameters.

```
public static function getInstance() {










}
```

Edit the line `self::$instance = new PDO('sqlite:dbName');` according to the new
parameters. For example with a MySQL database, the new line is

`self::$instance = new PDO("mysql:host=$servername;dbname=myDB", $username, $password);`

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

PDO is the default API for database connection. It bring robustness 
and safety to Quickxo. However, it is easy to switch to another API
 by modification of the static function getInstance of the class Db (file Db.php)
 
The first file included by the front contoller is **Config.php**. It is
a convenient place to store parameters changing from one website to 
another (folder location, certificate, ...)

The controller includes the view. This means that if session cookies
are used, they should be declared at the very beginning of each 
controller. For our example, HelloCommand should begin with:

```
<?php
session_name('nameOfTheSession');
session_start();
...
```

