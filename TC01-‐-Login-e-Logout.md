TC01 - Login e Logout

### Description


### Environment
http://www.automationpractice.pl/index.php

### Test Data
User: curso_teste_3@gmail.com

### Test Script

**Given** the user "test_user" is registered<br>
And the user is on the Sign in page<br>
**When** the user enters the email address"curso_teste_3@gmail.com"<br>
And the user enters the password "abc.123"<br>
And the user clicks the Sign in button<br>
**Then** the user should be redirected to the homepage<br>
And the user should see a welcome message "**Welcome to your account. Here you can manage all of your personal information and orders**."
