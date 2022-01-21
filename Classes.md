📙 **BaseTests** 

```
public class BaseTests {

private WebDriver driver;
protected HomePage homePage;

@BeforeClass
public void setUp () {
    System.setProperty("webdriver.chrome.driver", "resources/chromedriver.exe");
    driver = new ChromeDriver();
    driver.get("http://the-internet.herokuapp.com/");
    driver.manage().window().maximize();
    homePage = new HomePage(driver);
}
@AfterClass
public void tearDown(){
    driver.quit();
}

}
```







