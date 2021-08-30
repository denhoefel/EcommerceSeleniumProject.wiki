# WebElements

### 👁️ Find Element


````WebElement inputsLink = driver.findElement(By.linkText("Inputs"));````

_Simple find element in the screen_

### 👀 Find Elements
```` List<WebElement> links = driver.findElements(By.tagName("a"));````
```` System.out.println(links.size()); ````

_Check the number of elements in a list_


### 🖱️ Click Elements
````inputsLink.click();````