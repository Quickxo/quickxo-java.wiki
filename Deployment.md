## Initial deployement right after download from GitHub ##

quickxo-java is uploaded as an Eclipse (Oxygene 2) Dynamic Web Project with 
apache-tomcat-9.0.2. It can easily be imported in Eclipse after download as 
described below:

- Rename quickxo-java-master to **quickxo-java** after unzip of the downloaded 
project from GitHub 
- Move the  **quickxo-java** project out of the **Eclipse Workspace** folder if it is there (mandatory)
- Click on File/Import...


<img src="https://github.com/Quickxo/quickxo-php-demo/blob/master/public/images/deployment.png" width="400">


- Select **Existing project into Workspace**


<img src="https://github.com/Quickxo/quickxo-php-demo/blob/master/public/images/deployment1.png" width="400">


- check **Select root directory**, browse to the **quickxo-java** folder location and click **Finish**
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
the procedure will be almost the same on Linux and/or with a service installer.

<img src="https://github.com/Quickxo/quickxo-php-demo/blob/master/public/images/import7.png" width="400">

















- quickxo-java runs in Eclipse


<img src="https://github.com/Quickxo/quickxo-php-demo/blob/master/public/images/deployment4.png" width="400">


- Tomcat still running in Eclipse, open a browser and type in the following URL: 

**http://localhost:8080/quickxo-java/**

The website is up and running !


<img src="https://github.com/Quickxo/quickxo-php-demo/blob/master/public/images/deployment5.png" width="400">


- test the error page with a non-existent webpage: 

**http://localhost:8080/quickxo-java/?command=nopage**

The 404 quickxo page is loaded:


<img src="https://github.com/Quickxo/quickxo-php-demo/blob/master/public/images/deployment6.png" width="400">


- test again an existing page with the URL: 

**http://localhost:8080/quickxo-java/?command=home**

The deployment is completed.


<img src="https://github.com/Quickxo/quickxo-php-demo/blob/master/public/images/deployment7.png" width="500">



***

## Initial configuration changes ##

Quickxo-java is of course independant of the server: Glassfish, 
JBoss, Wildfly, Jetty, JOnAS, Blazix will run quickxo-java as well.

The IDE also is optional, Netbeans or IntelliJ IDEA will be good IDE
for deployment.

Servlet version has been kept low (version 2.4, september 2003) for
compatibility purpose. It can be upgraded without any problem or 
also downgraded if a special attention is given to **web.xml** 
configuration file. 

Quickxo internal structure is also flexible, it is uploaded as a 
2 folders set:

- **src** folder containing 4 Java packages:

**com.quickxo.controllers**: contains the Front Controller **Controller**
whose name could enter in conflict with another class. It has been 
placed in a package to avoid this eventuality.

**com.quickxo.controllers.commands**: all action classes are located in this
package so that they have their namespace.

**com.quickxo.controllers.commands.classes**: helper classes folder

**com.quickxo.models**: model classes folder

- **views**: contains all the JSP and other image, Javascript and CSS
resources

This can be modified at will for another folder structure.

no index.jsp: Due to the Front Controller design pattern and its
associated URL mapping (<url-pattern>/</url-pattern>), no index.jsp
file is necessary and should be avoided even if it forwards requests
to the Front Controller. But this can be changed also if necessary.

The Front Controller has been implemented as a servlet instead of a 
JSP file because it runs faster as JSPs have a transition phase for 
converting from JSP page to a Servlet file (JSP is compiled into a 
Java servlet before execution). Also, the controller does not process 
any HTML directly and does not need JSP flexibility to manipulate 
Web pages design. However, the controller servlet's code can be moved to
a JSP file is necessary.

PHP config.php file is replaced by web.xml configuration file and 
the above business packages structure as allowed by JAVA context.

 