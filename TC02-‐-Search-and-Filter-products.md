
## Description
This test case verifies the functionality of searching and filtering products on the website. The steps outline the process of performing a product search, applying filters, and validating the displayed results based on the applied filters.

## Environment
http://www.automationpractice.pl/index.php

## Test Data
Search Keyword: "Dress"
Filter Category: "Women"
Filter Size: "M"
Filter Color: "Black"

## Test Script
**Given** the user is on the homepage<br>
**When** the user enters the search keyword "Dress" in the search bar<br>
And the user clicks the Search button<br>
**Then** the user should be redirected to the search results page<br>
And the user should see products related to the keyword "Dress"<br>

When the user applies the filter for category "Women"<br>
And the user applies the filter for size "M"<br>
And the user applies the filter for color "Black"<br>
Then the user should see filtered results<br>
And all displayed products should match the filters applied (category: "Women", size: "M", color: "Black")<br>