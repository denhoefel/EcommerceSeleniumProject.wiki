_On this tutorial, you will learn how to automate tests via Selenium Webdriver with Java and TestNG. The page being automated is http://the-internet.herokuapp.com/, which contains many examples of different pages. The tutorial will explain how to test the "Login page" area._

The whole content is provided by the Test Automation University available [here](https://testautomationu.applitools.com/selenium-webdriver-tutorial-java/)

# Setup
![Setup](https://cdn-icons-png.flaticon.com/128/826/826073.png)
## 1 - Download and installation

* **Download the Resources**

The first thing to do is to download the resources to run selenium on your pc. Click [here](https://github.com/denhoefel/TestAutomation/wiki/Selenium-Setup#-resources) to download them.

* **Create a new Maven Project in InteliJ**

You can find the details on how to create the Maven Project [here](https://github.com/denhoefel/TestAutomation/wiki/InteliJ-New-Project)

* **Add the Properties and Maven Dependencies in the pom.xml file**

Open the pom.xml file and add the [properties](https://github.com/denhoefel/TestAutomation/wiki/Dependencies#properties) to compile and the maven [dependencies](https://github.com/denhoefel/TestAutomation/wiki/Dependencies#dependencies)

* **Add ChromeDriver to the project**

Add ChromeDriver in the resources folder. Details [here](https://github.com/denhoefel/TestAutomation/wiki/Selenium-Project-Structure#-resources)

**Big Picture of the Project Folder Structure**

![image](https://github.com/denhoefel/EcommerceSeleniumProject/assets/54753478/37b32b7b-5889-4b5b-9339-4953923321ce)


# Framework 
![1958764](https://user-images.githubusercontent.com/54753478/158678850-a1a94117-236f-4b13-ba04-4927850fd38c.png)

![image](https://user-images.githubusercontent.com/54753478/158683858-38e12b30-edd3-4c09-bf4f-eb3be9992ade.png)

## 2 - Base Tests
_This class will be responsible to configure the webdriver. It will inform what happens before and after the test execution, configuring the webDriver, maximizing the window, getting the initial page, instantiating a 'PROTECTED' HomePage object. This object will be re-used in the test classes_
* **Create the Base package and the BaseTests Class inside**
   * Package [here](https://github.com/denhoefel/TestAutomation/wiki/Selenium-Project-Structure#-base)
   * Class [here](https://github.com/denhoefel/TestAutomation/wiki/Classes#basetests)

# Page objects
![webpages](https://cdn-icons-png.flaticon.com/128/718/718110.png) 

![image](https://user-images.githubusercontent.com/54753478/158709655-54dd5191-4950-46a3-a1bc-97a18cace2d1.png)


_Page Object model is an object design pattern in Selenium, where web pages are represented as classes, and the various elements on the page are defined as variables on the class. All possible user interactions can then be implemented as methods on the class_
## 3 - Home Page
_This class is the first page that you can see in the application. From this page, you can go to the other ones. You don't need to create the link to all the pages, only for the ones that you will use in the test._

* **Create the Pages package and the HomePage Class inside**
   * Package [here](https://github.com/denhoefel/TestAutomation/wiki/Selenium-Project-Structure#-pages)
   * Class [here](https://github.com/denhoefel/TestAutomation/wiki/Classes#homepage---before-adding-the-link-to-new-pages)

* **Update the HomePage by adding the actions to go to other pages**
   * Class [here](https://github.com/denhoefel/TestAutomation/wiki/Classes#homepage---update-1)

## 4 - Login Page
_This class can be accessed from the home page. You will provide the credentials and log in to the system, going to a 3rd page that contains the assertion._
* **Create the LoginPage Class inside the pages package**
   * Class [here](https://github.com/denhoefel/TestAutomation/wiki/Classes#login-page)


## 5 - Secure Area Page
_This class is shown to the user when the credentials are provided and the system gets accessible._ 
* **Create the SecureAreaPage Class inside the pages package**
   * Class [here](https://github.com/denhoefel/TestAutomation/wiki/Classes#secure-area-page)

# Tests
![Tests](https://cdn-icons-png.flaticon.com/128/1581/1581884.png)

_This class contains the import of testNG and assertEquals to run the test and assert it. The class should extend BaseTests to receive all the attributes or methods from the father class._
* **Create the LoginTests class inside the Tests>Java package**
   * Class [here](https://github.com/denhoefel/TestAutomation/wiki/Classes#-logintests)