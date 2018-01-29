## Quickxo folder structure ##

Quickxo contains 2 folders: 

![Folders](https://github.com/Quickxo/Quickxo-Demo/blob/master/public/images/quickxo-java-folder.png)

- **src**: This folder contains the Java package based front controller: **Controller.java**
There is no need to modify this file except to add a dispatcher as explained earlier. It
also contains the sub-folder **commands**: This sub-folder contains all the action classes which
are instantiated by the front controller. Each action class
is related to a Web page and contains its logic, separated from its design.
This is one criteria of the MVC design pattern. Above all, this folder contains
the file **Command.java** which defines the **Command** interface
that all action classes extend:

```
public interface Command {
	
	public void execute(HttpServletRequest request, HttpServletResponse response);

}
```

All action classes are extending this interface, hence they 
all implement the **execute** method which contains the logic of the
related Web page. Commands also contains a sub-folder: **classes**: This
sub-folder is supposed to contain helper classes that could be used by
more than one controller, allowing code reuse.

The src folder also contains the **com.quickxo.models** package: This is another criteria of the MVC design pattern, 
separation of the database logic. Quickxo rely on Java Database Connectivity (JDBC) API to manage database logic. This folder contains 
the file **Db.java** which has to be adapted to comply with 
the local database constraints and parameters. By default, Quickxo
uses **Sqlite** database **dbName**. These parameters have obviously 
to be adapted. **Db.java** implements the singleton design 
pattern to guarantee that only one instance of the connection 
is opened. This file can be customized also to add CRUD database
operation.

- **views**: The **views** folder contains all
the files describing the design of each page. As seen earlier, these
files are included at the end of the process by Quickxo. That way, all
the logic has already been computed by the controllers and is ready to be
displayed in the pages. These JSP files should contain only a very limited subset 
of JAVA commands for writing (System.out.println) and looping (for, while, do) operation. 
JAVA has then a function of templating language. All the other content 
is HTML, CSS and Javascript code. This is the "V" (View) of the MVC design 
pattern. It should be unnecessary to look for a bug in a view file, otherwise this 
would indicate a bad implementation of MVC design pattern as all logic must 
be located in controller files.



