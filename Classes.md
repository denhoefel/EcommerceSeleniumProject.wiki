📙 **BaseTests** ⭐ 

_While this class is created you will need to create a "HomePage" class as well_
```
public class BaseTests {

private WebDriver driver;
protected HomePage homePage;

@BeforeClass
public void setUp () {
    System.setProperty("webdriver.chrome.driver", "resources/chromedriver.exe"); //informing the webdriver and location
    driver = new ChromeDriver(); //instantiate ChromeDriver
    driver.get("http://the-internet.herokuapp.com/"); //access to the page you want to test
    driver.manage().window().maximize(); //maximize the window
    homePage = new HomePage(driver); //the object homePage will receive the URL so you can start the tests from there
}
@AfterClass
public void tearDown(){
    driver.quit();
}

}
```

📄 **HomePage** ⭐ 






