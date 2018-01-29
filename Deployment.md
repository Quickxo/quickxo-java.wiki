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
- the **quickxo-java** is created by Eclipse


<img src="https://github.com/Quickxo/quickxo-php-demo/blob/master/public/images/deployment2.png" width="400">


- right-click on **quickxo-java** project and select **Run As** and **1 Run on Server**


<img src="https://github.com/Quickxo/quickxo-php-demo/blob/master/public/images/deployment3.png" width="400">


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

