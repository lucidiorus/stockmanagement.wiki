# Stock Management Rest Microservice wiki!

This project contains a Stock Management application for products built as a Rest Microservice. To build the project has been used Spring Boot. The dependencies of the project are managed with maven and are included in the pom.xml file.

## Build the project
Donwload the project from git into a system folder. Enter into the root folder "stockmanagement-master" and run the next command "mvnw clean install"

**C:\stockmanagement-master>mvnw clean install**

This command check all the test, build the project and give the results of the process

If the test has passed and the build was successful, go to the "target" folder and run the next command "java -jar stockmanagement-0.0.1-SNAPSHOT.jar"

**C:\stockmanagement-master\target>java -jar stockmanagement-0.0.1-SNAPSHOT.jar**

## Using the Stock Management Application

Once the stockmanagement application is running, a embedded tomcat server in running on the port 8080. So we can access to the API REST through a web browser

Mockup Data Products: To test the application it has been used a list of 4 products with the next characteristics. This products are stored directly in memory. The following step of the exercise would be to create a database and the DAO layer to access to the data.

The data for test are  

Product product1 = new Product(1, "Product1 Name", "Description for product1", 5);

Product product2 = new Product(2, "Product2 Name", "Description for product2", 10);

Product product3 = new Product(3, "Product3 Name", "Description for product3", 15);

Product product4 = new Product(4, "Product4 Name", "Description for product4", 20);

Product(id, name, description, stock);


### @RequestMapping(value = "/getAllProductsInfo", method = RequestMethod.GET)

We can use this service to get all the products stored in the database. For this purpose we need to access in a browser to http://localhost:8080/getAllProductsInfo

The result is a list in json format with all the existing products in the database

![getAllProductsInfo](https://github.com/lucidiorus/stockmanagement/blob/master/images/getAllProducts.png)


### @RequestMapping(value = "/getProductInfo", method = RequestMethod.GET)

We can use this service to get the information about a specific product stored in the database given its product Id. For this purpose we need to access in a browser to http://localhost:8080/getProductInfo?id=ID_OF_PRODUCT

Where ID_OF_PRODUCT has to be replaced with the id number of the product desired

The result is the product information in json format

![GetProudctInfo](https://github.com/lucidiorus/stockmanagement/blob/master/images/getProductInfoById.png)


### @RequestMapping(value = "/refillProductStock", method = RequestMethod.GET)

We can use this service to refill the stock of a product. It is necessary to indicate the Id of the product and the quantity to increment the stock. For this purpose we need to access in a browser to http://localhost:8080/refillProductStock?id=ID_OF_PRODUCT&quantity=QUANTITY_TO_INCREMENT

Where ID_OF_PRODUCT has to be replaced with the id number of the product desired and QUANTITY_TO_INCREMENT with the units of the product to increment the stock

The result is the product information of the updated product in json format

![RefillProduct](https://github.com/lucidiorus/stockmanagement/blob/master/images/refillProductStock.png)


### @RequestMapping(value = "/decreaseProductStock", method = RequestMethod.GET)

We can use this service to decrease the stock of a product. It is necessary to indicate the Id of the product and the quantity to decrement the stock. For this purpose we need to access in a browser to http://localhost:8080/decreaseProductStock?id=ID_OF_PRODUCT&quantity=QUANTITY_TO_DECREMENT

Where ID_OF_PRODUCT has to be replaced with the id number of the product desired and QUANTITY_TO_DECREMENT with the units of the product to decrement the stock

The result is the product information of the updated product in json format

![DecreaseProduct](https://github.com/lucidiorus/stockmanagement/blob/master/images/decreaseProductStock.png)


## Testing the application

To test the application it has been used junit. The created tests access to the API REST controller and check the correct functionality of the different services offered by the application. 
It is checked that the list of products retrieve is correct.
It is checked that the information about one specific product is correct.
It is checked that the refill REST service increments the stock of the product correctly.
It is checked that the decrease REST service decrements the stock of the product correctly. 


## Application Structure

![proyect Structure](https://github.com/lucidiorus/stockmanagement/blob/master/images/proyectStructure.png)

In the image above we can observe the folder structure of the proyect.

### es.lvacas.stockmanagement
We have the package es.lvacas.stockmanagement which contains the class StockmanagementAplication.java which is the entry point of the application.

### es.lvacas.stockmanagement.model
This package contains the model of the objects to be used by the application and stored in the database. It has been used the JPA annotations in the product object. These annotations would allow to match the object with the corresponding tables in the database. Although now is not being used a database, it should be the next step in the development of the stock management.

### es.lvacas.stockmanagement.restcontroller
This package contains the class with all the possible API REST methods that can be used to access to the stock management application as a REST SERVICE. To deocuple this layer of controller from the data layer, it has been used a service layer which is in charge of providing the needed services to the controller.
The StockRestController handles all the requests via http and calls the corresponding service to get the needed data and carry out the corresponding processing.

### es.lvacas.stockmanagement.service
This package contains all the services which works between the controllers and the DAO layers. In this project it has not been created a DAO layer so the service access directly to the data, but it should be the next step in order to decouple the different functionalities of the project.

### es.lvacas.stockmanagement.StockmanagementRestControllerTest.java
This class is implemented to carry out all the test to be check over the rest controller API.

### pom.xml
Contains all the dependencies of the project.

