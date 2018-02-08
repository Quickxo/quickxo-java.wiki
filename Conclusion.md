## Conclusion and remarks ##

Quickxo is a convenient and serviceable tool which allows to get a fast MVC website up 
and running in few minutes with a total knowledge of each of its 
lines of code.

***

## Servlet API version ##

Quickxo uses Servlet API version 2.4 released in 2003 for compatibility
 with web.xml and XML Schema and will run fine with any higher version.

***

## Template engine ##

The speed of plain JAVA used by Quickxo cannot be matched by any template engine 
built atop it. The drawback is that the full power of JAVA is available 
to the output, which is a benefit like it can be sometime problematic,
 for a CMS for example. Anyway, there is no constraint to consider
  before choosing a template engine atop of Quickxo.
  
***

## Testing ##
  
Testing static methods is generally considered as a 
bit hard. There are 2 statics methods to test 2 which must be refactored to 
make it unit-testable.

***

## External components ##
  
Quickxo can easilly be enhanced by any external JAVA library to manage cache, 
translation, workflow, ldap, etc...

***

## JDBC ##

There is no special difficulty to another library instead of JDBC, you 
 just have to adapt the **Db** class accordingly.

***

## Ajax ##

JQuery or any Ajax framework will run correctly, their calls are processed by the controller 
with or without a dispatcher added especially to handle
 Ajax calls. Without dispatcher, Ajax calls are adressed like 
 standard pages.

***

## License ##
  
Quickxo is licensed under [**The MIT License**](https://opensource.org/licenses/MIT) with no conditions 
whatsoever.    
  
*** 

## Quickxo-Demo  ##

A small website is available to get a working example of Quickxo
on Github, it uses a fully operational Sqlite database.
Some parts of this demo website also use **curl** and **soap**.

[Test the demo !](https://github.com/Quickxo/quickxo-java-demo)

A live version of the demo website is also available but without Webservices 
because of Web hosting service limitations not allowing cURL and SOAP PHP extensions
to be loaded. 

[Check the demo !](http://quickxo.free.fr/)

This light version is also powered by MySQL (SQLite not allowed). 

The is the PHP version (JAVA not allowed) but the implementation is exactly the same:

- **Front Controller at index.jsp level** 

- **Model2 and Passive views MVC**

- **Same action classes and folder structure**

Quickxo is implemented in the exact same way with languages as different as JAVA and PHP ! A developer
switching from JAVA to PHP context will not see any difference between
each environment, which is really valuable.