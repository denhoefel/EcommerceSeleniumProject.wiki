# ✍🏻 Methods

### setUp
````
public void setUp (){

System.setProperty("webdriver.chrome.driver","resources/chromedriver.exe");
driver = new ChromeDriver();
driver.get("http://the-internet.herokuapp.com/");

System.out.println(driver.getTitle());
}
````