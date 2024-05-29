TC01 - Login e Logout

### Description


### Environment
http://www.automationpractice.pl/index.php

### Test Data
User: curso_teste_3@gmail.com

### Test Script

**Given** the user "test_user" is registered<br>
And the user is on the login page<br>
**When** the user enters the username "test_user"<br>
And the user enters the password "password123"<br>
And the user clicks the login button<br>
**Then** the user should be redirected to the homepage<br>
And the user should see a welcome message "Welcome, test_user"
