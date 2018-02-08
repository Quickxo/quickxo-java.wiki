## Deployment from the repository ##

A much more detailled Quickxo-java deployment tutorial for Java EE, Tomcat and Eclipse 
beginners is available **[here](https://github.com/Quickxo/quickxo-java/wiki/Tutorial)**.

quickxo-java is uploaded as an Eclipse (Oxygene 2) Dynamic Web Project with 
apache-tomcat-9.0.2. It can easily be imported in Eclipse after download as 
described below:

- Rename quickxo-java-master to **quickxo-java** after unzip of the downloaded 
project from GitHub 
- Import it in Eclipse (File/Import/Existing Projects into Workspace...)
- Right-click on the project, **Refactor**, **Rename** if you want another name
than quickxo-java
- Configure a server, preferably Tomcat
- Select **Run As** and select **1 Run on Server**

Compared to quickxo-php, quickxo-java is shipped with a fully functionnal SQLite3 database
**Northwind.db** and **SQLite** JDBC Driver store in **WEB-INF/lib** folder. Northwind database 
is located in **WEB-INF/db**. The default home page also contains some
code to validate SQLite configuration. 

- **quickxo-java** in locally deployed in Eclipse context

<img src="https://github.com/Quickxo/quickxo-php-demo/blob/master/public/images/import14.png" width="600">

***

## Deployment out of Eclipse ##

The website runs in Eclipse, it can be deployed on the server:

- Locate **webapps** deployment folder in Tomcat's installation folder.
A **Web Archive** (WAR file extention) will be put in it so that Tomcat will automatically create 
quickxo-java website folder as a standalone dynamic website running in Tomcat context.

- right-click on **quickxo-java**, select **Export** and click on **WAR file**  

<img src="https://github.com/Quickxo/quickxo-php-demo/blob/master/public/images/deploy1.png" width="400">

Eclipse should be closed to free port 8080.

- put the resulting **quickxo-java.war** file in Tomcat's **webapps** folder

<img src="https://github.com/Quickxo/quickxo-php-demo/blob/master/public/images/deploy5.png" width="300">

- make Tomcat deploy the website: locate Tomcat **bin**
binaries folder and the two following batch files: **startup.bat** and **shutdown.bat**:
- double-click on **startup.bat** and wait a couple of seconds: Tomcat starts up, 
extracts quickxo-java from its archive file and installs it in webapps folder
- test the website: Open a Web browser and type in the URL 

**http://localhost:8080/quickxo-java/**

The website is up and running !

<img src="https://github.com/Quickxo/quickxo-php-demo/blob/master/public/images/deploy9.png" width="600">

- test the error page with a non-existent webpage: 

**http://localhost:8080/quickxo-java/?command=nopage**

The 404 quickxo page is loaded:

<img src="https://github.com/Quickxo/quickxo-php-demo/blob/master/public/images/deploy10.png" width="400">

- test again an existing page with the URL: 

**http://localhost:8080/quickxo-java/?command=home**

The deployment is completed

<img src="https://github.com/Quickxo/quickxo-php-demo/blob/master/public/images/deploy11.png" width="600">

- double-click on **shutdown.bat** to close Tomcat

***

## Initial configuration changes ##

Once deployed, quickxo-java structure appears very simple:

<img src="https://github.com/Quickxo/quickxo-php-demo/blob/master/public/images/quickxo-java-deployed1.png" width="400">

Opening WEB-INF folder shows the internal package structure similar 
to quickxo-php's structure, this is the same implementation.

<img src="https://github.com/Quickxo/quickxo-php-demo/blob/master/public/images/quickxo-java-deployed2.png" width="400">

Fully unfolded, WEB-INF folder shows a minimum complete database-ready MVC website with a very simple structure. Easy to 
maintain and already almost complete. The much more complete Java demo website has almost the same initial structure

<img src="https://github.com/Quickxo/quickxo-php-demo/blob/master/public/images/quickxo-java-deployed3.png" width="500">

Quickxo-java is of course independant of the server: Glassfish, 
JBoss, Wildfly, Jetty, JOnAS, Blazix will run quickxo-java as well.

The IDE also is optional, Netbeans or IntelliJ will be good IDE
for deployment.

Servlet version has been kept low (version 2.4, september 2003) for
compatibility purpose. It can be upgraded without any problem or 
also downgraded if a special attention is given to **web.xml** 
configuration file. 

Quickxo internal structure in Eclipse is also flexible, it is uploaded as a 
2 folders set:

- **src** folder containing 4 Java packages:

**com.quickxo.controllers**: contains the Front Controller **Controller**
whose name could enter in conflict with another class. It has been 
placed in a package to avoid this eventuality.

**com.quickxo.controllers.commands**: all action classes are located in this
package so that they have their namespace.

**com.quickxo.controllers.commands.classes**: helper classes and beans folder

**com.quickxo.models**: model classes folder

- **views**: contains all the JSP and other image, Javascript and CSS
resources

This can be modified at will for another folder structure.

no index.jsp: Due to the Front Controller design pattern and its
associated URL mapping (url-pattern>/index.jsp<), no index.jsp
file is necessary and should be avoided even if it forwards requests
to the Front Controller. But this can be changed also if necessary.

The Front Controller has been implemented as a servlet instead of a 
JSP file because it runs faster as JSPs have a transition phase for 
converting from JSP page to a Servlet file (JSP is compiled into a 
Java servlet before execution). Also, the controller does not process 
any HTML directly and does not need JSP flexibility to manipulate 
Web pages design. However, the controller servlet's code can be moved to
a JSP file is necessary.

***

## SQLite database ##

Quickxo-java is implemented with a SQLite database. This particularity makes
it immediatly usable. It also justify the use of a dedicated model
class, **Db.java**. Indeed, Java websites often use datasources with context.xml and web.xml to 
implement a database functionality. But in the case of SQLite, the path
cannot be relative for example with Tomcat which considers the root folder as 
beeing in Catalina's folder, outside of the website's folder. Therefore, the 
website cannot rely totally on the server's root folder name and 
 an absolute path is necessary, which depends on the server and cannot
be stored in xml files. The model class Db.java can compute this absolute 
path at runtime independently of the server specificities.
 