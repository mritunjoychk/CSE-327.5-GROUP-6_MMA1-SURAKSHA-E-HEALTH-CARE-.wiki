## Title: Login
**Actor:** User, Admin
### Scenario:
1. User can view the login page.
2. Admin can view the login page.
### Exception:
1. Required page not found.
2. No database connection.
### Precondition:
1. The user must have internet connection.
2. The admin must have internet connection.
3. Users are registered.
4. Admin must have login id and password.
### Postcondition:
1. Successful: Successfully login to the site.
2. Unsuccessful: Due to network work error, user and admin are unable to login.
3. Exception: Carefully logged out.
## Title: Get Emergency Services
**Actor:** User
### Scenario:
1. User has put his/her name, email address contact number for email. 
2. User can email for emergency medicine service.
3. User can request for blood service.
### Exception:
Too many requests from users at the same time might cause the server to slow down.
### Precondition:
1. Users must have internet connection.
2. User must have email and contact number.
3. Users are registered.
4. Users are logged in.
### Postcondition:
1. Successful: Users can get the emergency services.
2. Unsuccessful: Due to network error, user can’t get the emergency service.
3. Exception: Stay in the same page if possible.
