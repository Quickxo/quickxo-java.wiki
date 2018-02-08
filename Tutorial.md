## Deployment from GitHub's repository ##

**This tutorial is for Java EE, Tomcat and Eclipse beginners**

quickxo-java is uploaded as an Eclipse (Oxygene 2) Dynamic Web Project with 
apache-tomcat-9.0.2. It can easily be imported in Eclipse after download as 
described below:

- Rename quickxo-java-master to **quickxo-java** after unzip of the downloaded 
project from GitHub 
- Move the  **quickxo-java** project out of the **Eclipse Workspace** folder or out of
Tomcat's **webapps** folder if it is there (mandatory)
- Click on File/Import...

<img src="https://github.com/Quickxo/quickxo-php-demo/blob/master/public/images/deployment.png" width="400">

- Select **Existing project into Workspace**

<img src="https://github.com/Quickxo/quickxo-php-demo/blob/master/public/images/deployment1.png" width="400">

- check **Select root directory**, browse to the **quickxo-java** folder location, check **Copy projects into workspace** and click **Finish**

<img src="https://github.com/Quickxo/quickxo-php-demo/blob/master/public/images/import0.png" width="400">

- the **quickxo-java** project is created by Eclipse

<img src="https://github.com/Quickxo/quickxo-php-demo/blob/master/public/images/import1.png" width="400">

This project raises a lot of errors in Eclipse because of the lack of server. At first, the Java build path 
needs to be checked in order to confirm that the JRE and the server library are
in it:

- right-click on **quickxo-java** and select **Properties**.

<img src="https://github.com/Quickxo/quickxo-php-demo/blob/master/public/images/import2.png" width="400">

- select **Java Build Path** on the left and click on the **Order and Export** tab on the right

<img src="https://github.com/Quickxo/quickxo-php-demo/blob/master/public/images/import3.png" width="400">

- both JRE and server library need to be checked, the server will be unbound at this step. Click on **Apply and Close**.

- Right-click on the project, **Refactor**, **Rename** if you want another name
than quickxo-java otherwise go to the next step

<img src="https://github.com/Quickxo/quickxo-php-demo/blob/master/public/images/import15.png" width="500">

- right-click on **quickxo-java**, select **Run As** and select **1 Run on Server**

<img src="https://github.com/Quickxo/quickxo-php-demo/blob/master/public/images/import4.png" width="400">

- without server, a server selection dialog opens otherwise go to
the next step if a server is already installed. In this dialog, check **Manually define a new server** radio-button.

<img src="https://github.com/Quickxo/quickxo-php-demo/blob/master/public/images/import5.png" width="400">

- unfold the **Apache** entry of the top of the server list

<img src="https://github.com/Quickxo/quickxo-php-demo/blob/master/public/images/import6.png" width="400">


- check **Tomcat v9.0 Server** or higher. If it is not already installed, download
it on **http://tomcat.apache.org/**. This description is based on the 
binary core 64-bit Windows zip, without Service installer. However,
the procedure will be almost the same on Linux and/or with a service installer. Check
**Always use this server when running the project**

<img src="https://github.com/Quickxo/quickxo-php-demo/blob/master/public/images/import7.png" width="400">

- A Tomcat installation directory selection opens up

<img src="https://github.com/Quickxo/quickxo-php-demo/blob/master/public/images/import8.png" width="400">

- Browse and select Tomcat installation folder on the PC

<img src="https://github.com/Quickxo/quickxo-php-demo/blob/master/public/images/import9.png" width="400">

- **quickxo-java** must appear as configured on the right pane, otherwise add it

<img src="https://github.com/Quickxo/quickxo-php-demo/blob/master/public/images/import10.png" width="400">

- the server installation finishes with an error dialog box on start up, which is normal. Just click **OK**

<img src="https://github.com/Quickxo/quickxo-php-demo/blob/master/public/images/import11.png" width="400">

- The server configured, every error should have disappeared:

<img src="https://github.com/Quickxo/quickxo-php-demo/blob/master/public/images/import12.png" width="400">

- again, retry right-click on **quickxo-java**, select **Run As** and select **1 Run on Server**. This 
time, Tomcat starts up 

<img src="https://github.com/Quickxo/quickxo-php-demo/blob/master/public/images/import13.png" width="400">

- **quickxo-java** in locally deployed in Eclipse context

<img src="https://github.com/Quickxo/quickxo-php-demo/blob/master/public/images/import14.png" width="400">

***

## Deployment out of Eclipse ##

The website runs in Eclipse, it can be deployed on the server:

- Locate **webapps** deployment folder in Tomcat's installation folder.
A **Web Archive** (WAR file extention) will be put in it so that Tomcat will automatically create 
quickxo-java website folder as a standalone dynamic website running in Tomcat context.

- right-click on **quickxo-java**, select **Export** and click on **WAR file**  

<img src="https://github.com/Quickxo/quickxo-php-demo/blob/master/public/images/deploy1.png" width="400">

- select a destination for the WAR file

<img src="https://github.com/Quickxo/quickxo-php-demo/blob/master/public/images/deploy2.png" width="400">

- choose desktop for example

<img src="https://github.com/Quickxo/quickxo-php-demo/blob/master/public/images/deploy3.png" width="400">

- check **Export source files** to see quickxo internal organisation and 
**Overwrite existing file**. Sources should never be deployed on a production server

<img src="https://github.com/Quickxo/quickxo-php-demo/blob/master/public/images/deploy4.png" width="400">

Now, Eclipse should be closed to free port 8080.

- put the resulting **quickxo-java.war** file in Tomcat's **webapps** folder

<img src="https://github.com/Quickxo/quickxo-php-demo/blob/master/public/images/deploy5.png" width="300">

- it's time now to make Tomcat deploy the website: locate Tomcat **bin**
binaries folder and the two following batch files: **startup.bat** and **shutdown.bat**:

<img src="https://github.com/Quickxo/quickxo-php-demo/blob/master/public/images/deploy6.png" width="400">

- double-click on **startup.bat** and wait a couple of seconds: Tomcat starts up, 
extracts quickxo-java from its archive file and installs it in webapps folder

<img src="https://github.com/Quickxo/quickxo-php-demo/blob/master/public/images/deploy8.png" width="400"> 
 
**quickxo-java** folder appears right after. The website is fully deployed on the server

<img src="https://github.com/Quickxo/quickxo-php-demo/blob/master/public/images/deploy7.png" width="400">

- it's time now to test the website: Open a Web browser and type in the URL 

**http://localhost:8080/quickxo-java/**

The website is up and running !

<img src="https://github.com/Quickxo/quickxo-php-demo/blob/master/public/images/deploy9.png" width="500">

- test the error page with a non-existent webpage: 

**http://localhost:8080/quickxo-java/?command=nopage**

The 404 quickxo page is loaded:

<img src="https://github.com/Quickxo/quickxo-php-demo/blob/master/public/images/deploy10.png" width="400">

- test again an existing page with the URL: 

**http://localhost:8080/quickxo-java/?command=home**

The deployment is completed

<img src="https://github.com/Quickxo/quickxo-php-demo/blob/master/public/images/deploy11.png" width="500">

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

**com.quickxo.controllers.commands.classes**: helper classes and Java beans folder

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

The SQLite library is stored in WEB-INF/db folder and can be used without
constraint. However, datasources can also be use in parralel, or even ORMs (Object-Relational Mapping)

Compared to Quickxo-php, Quickxo-java comes with a filled and functional SQLite database: Northwind.db. This
is to check the database correct operating which is much more 
tricky to set than with Quickxo-php which can rely on SQLite availability
by default on Apache server for example. 
 