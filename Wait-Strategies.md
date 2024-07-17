The Wait Strategies are added inside the BaseTests class.


## ImplicitlyWait - FOR THE ENTIRE PROJECT
![image](https://user-images.githubusercontent.com/54753478/168053213-3985b64a-095b-4e9c-9621-52e5ca8c3517.png)

```
 driver.manage().timeouts().implicitlyWait(25, TimeUnit.SECONDS);

``` 

_Any time webdriver needs to interact with the element, it will wait until x time until finds the element. If the time is up, then it will throw an exception. It will be set at the project level, waiting for this amount of time to all interactions._

## explicitlyWait- FOR THE SPECIFIC METHOD

![image](https://user-images.githubusercontent.com/54753478/215909165-1d9a4bef-85d5-4914-a42f-85858803540e.png)

```
WebDriverWait wait = new WebDriverWait(driver, 5);
wait.unitl(ExpectedConditions.invisibiliyOf(element you have in the page that will disappear)

```


