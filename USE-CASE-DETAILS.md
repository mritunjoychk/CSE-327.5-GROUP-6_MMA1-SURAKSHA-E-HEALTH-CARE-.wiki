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
## Title: Blood Service.
**Actor:** User
### Scenario:
1.	The user must pick between donating and requesting.
2.	To request or give blood, the user must provide his or her name, age, blood group, NID number/Passport number/Birth Certificate number, contact number, email address, and location.
3.	If the user wishes to give blood, he or she can look at the list of requests.
4.	The user can look for blood by blood group to see whether it's available.
### Exception:
1.	The server cannot handle an excessive number of requests.
2.	Server traffic can be caused by having too many users online at the same time.
3.	Error with user input.
### Precondition:
1.	Users have gadgets that can connect to the internet.
2.	Users have access to the internet.
3.	Users are accustomed with online browsing and have the ability to engage with the website.
4.	The user has created an account on the system.
5.	To request or give blood, users must be logged into the system.
### Postcondition:
1.	Successful: The user was able to request or give plasma.
2.	Unsuccessful: Users are unable to request or give blood due to a server malfunction. The user will get an error notice, and the system will prompt them to try again.
3.	Exception: Stay on the same page.
## Title: Order Medicine
**Actor:** User
### Scenario:
1.	To order medicine, the user must provide his or her name, age, blood group, NID number/Passport number/Birth Certificate number, contact number, email address, and location.
2.	User has to choose the medicine he/she want to order.
3.	The user must enter the quantity of drugs he wishes to order.
4.	User have to choose the how he wanted pay the price. (ex. Cash on delivery or online payment )
5.	A confirmation email will be sent after succussing the order.
6.	After receiving the order, another email will be sent regarding confirmation of the receiving.
### Exception:
1.	The server cannot handle an excessive number of requests.
2.	Server traffic can be caused by having too many users online at the same time.
3.	Error in User Input.
### Precondition:
1.	The users are able to read and write in English.
2.	Users have gadgets that can connect to the internet.
3.	Users have access to the internet.
4.	Users are accustomed with online browsing and have the ability to engage with the website.
5.	The user has created an account on the system.
6.	To order tests from home, the user must be logged into the system.
### Postcondition:
1.	Successful: The user was able to order successfully.
2.	Unsuccessful: Users are unable to order due to lack of medicine.
3.	Exception: Stay on the same page.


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

##  Title: Consult with doctor
**Actor:** User
### Scenario:
1. To make an appointment, the user must provide their name, age, email address, and type of emergency.
2. If the user's request is accepted, they will be provided a connection to an online meeting.
3. In a message, the user might provide their medical history.
4. If all doctors are booked, the user will have to wait.
### Exception:
1. The server cannot handle an excessive number of requests.
2. If there are too many users online at the same moment, the server may become overburdened.
3. A problem with the user's input.
### Precondition:
1. Users have gadgets that can connect to the internet.
2. Users have access to the internet.
3. Users are comfortable with online browsing and have the ability to engage with the website.
4. The user must create an account on the system.
5. To consult with a doctor, the user must be logged into the system.



### Postcondition:
1. Successful: The user is able to consult with a doctor from the comfort of their own home.
2. Unsuccessful: Due to a server fault and the availability of physicians, users are unable to consult with doctors from their homes. The user will get an error notice, and the system will prompt them to try again.
3. Exception: If at all feasible, stay on the same page.


## Title: Search  Medicine
**Actor:** User
### Scenario:
1. To find similar drug brands, the user must enter the generic name of the medicine.
2. The user has the option of searching by drug name.
3. The pharmaceutical indication can be viewed by the user.
4. The price of the drug viewed by the user.
### Exception:
1. The server cannot handle an excessive number of requests.
2. If there are too many users online at the same moment, the server may become overburdened.
3. A problem with the user's input.


### Precondition:
1. Users have gadgets that can connect to the internet.
2. Users have access to the internet.
3. Users are comfortable with online browsing and have the ability to engage with the website.
4. The user must create an account on the system.
5. To search for comparable medicines, the user must be logged into the system.
### Postcondition:
1. Successful: The user was able to find similar medicines.
2. Unsuccessful: The user was unable to locate a similar drug due to a server difficulty and a database error. The user will get an error notice, and the system will prompt them to try again.
3. Exception: If at all feasible, stay on the same page.
