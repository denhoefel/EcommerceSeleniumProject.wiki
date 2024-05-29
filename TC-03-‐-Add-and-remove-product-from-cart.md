## Description
This test case verifies the functionality of adding and removing a product from the shopping cart on the website. The steps outline the process of adding a product to the cart, verifying its addition, and then removing the product from the cart, validating its removal.

## Environment
http://www.automationpractice.pl/index.php

## Test Data
Product: "Faded Short Sleeve T-shirts"

## Test Script
Given the user is on the homepage<br>
When the user searches for the product "Blouse" in the search bar<br>
And the user clicks the Search button<br>
Then the user should be redirected to the search results page<br>
And the user should see the product "Blouse" in the search results<br>

When the user clicks on the product "Blouse"<br>
Then the user should be redirected to the product detail page<br>
When the user selects the "M" size button<br>
Then the product be in stock<br>
When the user clicks the Add to cart button<br>
Then the product should be added to the shopping cart<br>
And a confirmation message "Product successfully added to your shopping cart" should be displayed<br>
When the user clicks on the Cart button<br>
Then the user should see the product "Blouse" in the cart<br>
When the user clicks the Delete (x) icon next to the product in the cart<br>
Then the product should be removed from the shopping cart<br>
And the cart should be empty<br>
And a message "Your shopping cart is empty" should be displayed<br>