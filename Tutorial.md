_On this tutorial, you will learn how to automate tests via Selenium Webdriver with Java and TestNG. The page being automated is http://the-internet.herokuapp.com/, which contains many examples of different pages. The tutorial will explain how to test the "Login page" area._

# Setup
![Setup](https://cdn-icons.flaticon.com/png/128/2482/premium/2482499.png?token=exp=1646354452~hmac=2330e4fbad284d7670cdf7e8a883cdcf)
## 1 - Download and installation

* **Download the Resources**

The first thing to do is to download the resources to run selenium on your pc. Click [here](https://github.com/denhoefel/TestAutomation/wiki/Selenium-Setup#-resources) to download them.

* **Create a new Maven Project in InteliJ**

You can find the details on how to create the Maven Project [here](https://github.com/denhoefel/TestAutomation/wiki/InteliJ-New-Project)

* **Add the Properties and Maven Dependencies in the pom.xml file**

Open the pom.xml file and add the [properties](https://github.com/denhoefel/TestAutomation/wiki/Dependencies#properties) to compile and the maven [dependencies](https://github.com/denhoefel/TestAutomation/wiki/Dependencies#dependencies)

* **Add ChromeDriver to the project**

Add ChromeDriver in the resources folder. Details [here](https://github.com/denhoefel/TestAutomation/wiki/Selenium-Project-Structure#-resources)

# Framework 
![Framework](https://cdn-icons.flaticon.com/png/128/4319/premium/4319207.png?token=exp=1646354311~hmac=f1749300335c28b8889e5fc5585effe3)
## 2 - Base Tests
_This class will be responsible to configure the webdriver. It will inform what happens before and after the test execution, configuring the webDriver, maximizing the window, get the initial page, instantiating the HomePage_
* **Create the Base package and the BaseTests Class inside**
   * Package [here](https://github.com/denhoefel/TestAutomation/wiki/Selenium-Project-Structure#-base)
   * Class [here](https://github.com/denhoefel/TestAutomation/wiki/Classes#basetests)

# Page objects
![webpages](https://cdn-icons-png.flaticon.com/128/718/718110.png) 

Page Object model is an object design pattern in Selenium, where web pages are represented as classes, and the various elements on the page are defined as variables on the class. All possible user interactions can then be implemented as methods on the class
## 3 - Home Page
_This class is the first page that you can see in the application. From this page, you can go to the other ones. You don't need to create the link to all the pages, only for the ones that you will use in the test.

* **Create the Pages package and the HomePage Class inside**
   * Package [here](https://github.com/denhoefel/TestAutomation/wiki/Selenium-Project-Structure#-pages)
   * Class [here](https://github.com/denhoefel/TestAutomation/wiki/Classes#homepage---before-adding-the-link-to-new-pages)

* **Update the HomePage by adding the actions to go to other pages**
   * Class [here](https://github.com/denhoefel/TestAutomation/wiki/Classes#homepage---update-1)

## 4 - Login Page
_This class can be accessed from the home page. You will provide the credentials and log in to the system, going to a 3rd page that contains the assertion.
* **Create the LoginPage Class inside the pages package**
   * Class [here](https://github.com/denhoefel/TestAutomation/wiki/Classes#login-page)


## 4 - Secure Area Page
_This class is shown to the user when the credentials are provided and the system gets accessible. 
* **Create the SecureAreaPage Class inside the pages package**
   * Class [here](https://github.com/denhoefel/TestAutomation/wiki/Classes#secure-area-page)

# Tests
![Tests](https://cdn-icons-png.flaticon.com/128/1581/1581884.png)