# WebElements
## Find and Click elements
### 👁️ Find Element (1)


````WebElement inputsLink = driver.findElement(By.linkText("Inputs"));````

_Simple find element in the screen_

### 👀 Find Elements (Many)
```` List<WebElement> links = driver.findElements(By.tagName("a"));````
```` System.out.println(links.size()); ````

_Check the number of elements in a list_


### 🖱️ Click Elements
````inputsLink.click();````

## Advanced Elements
Use the **Actions** class from Selenium