## Title: Login
**Actor:** User, Admin
### Scenario:
1. User can view the login page.
2. Admin can view the login page.
### Exception:
1. Required page not found.
2. No database connection.
### Precondition:
1. The user must have an internet connection.
2. The admin must have an internet connection.
3. Users are registered.
4. Admin must have login id and password.
### Postcondition:
1. Successful: Successfully log in to the site.
2. Unsuccessful: Due to network work error, users and admin are unable to log in.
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
3.	Users are accustomed to online browsing and can engage with the website.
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
2.	User has to choose the medicine he/she wants to order.
3.	The user must enter the number of drugs he wishes to order.
4.	User has to choose the how he wanted to pay the price. (ex. Cash on delivery or online payment )
5.	A confirmation email will be sent after succussing the order.
6.	After receiving the order, another email will be sent regarding confirmation of the receiving.
### Exception:
1.	The server cannot handle an excessive number of requests.
2.	Server traffic can be caused by having too many users online at the same time.
3.	Error in User Input.
### Precondition:
1.	The users can read and write in English.
2.	Users have gadgets that can connect to the internet.
3.	Users have access to the internet.
4.	Users are accustomed to online browsing and can engage with the website.
5.	The user has created an account on the system.
6.	To order tests from home, the user must be logged into the system.
### Postcondition:
1.	Successful: The user was able to order successfully.
2.	Unsuccessful: Users are unable to order due to a lack of medicine.
3.	Exception: Stay on the same page.


## Title: Get Emergency Services
**Actor:** User
### Scenario:
1. User has put his/her name, email address contact number for email. 
2. Users can email for emergency medical services.
3. Users can request blood service.
### Exception:
Too many requests from users at the same time might cause the server to slow down.
### Precondition:
1. Users must have an internet connection.
2. User must have an email and contact number.
3. Users are registered.
4. Users are logged in.
### Postcondition:
1. Successful: Users can get the emergency services.
2. Unsuccessful: Due to a network error, the user can’t get the emergency service.
3. Exception: Stay on the same page if possible.

##  Title: Consult with Doctor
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
1. Successful: The user can consult with a doctor from the comfort of their own home.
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

## Title: Update Medicine List
**Actor:** Admin
### Scenario:
1.  Admin can view the Admin Dashboard page.
1.  In the admin dashboard, there will be an option name Medicine List where an admin needs to enter generic names of medicine, medicine name, power, quantity, and the updated price for adding a medicine successfully into the list.
1.  Admin can modify any information regarding medicine and its details.
1.  Admin can also delete a medicine from the list by choosing the delete medicine option from the Admin Dashboard.
1.  Admin can update this list at any time.  
### Exception:
 1. Required page not found.
1.  No database connection.
1.  Stockout medicine.
1.  Drug shortages in the market.
### Precondition:
 1. The admin must have an internet connection.
1.  Admin must have login id and password.
1.  Medicines are available in the market.
1.  Medicines list is up to date regularly.
### Postcondition:
1. Successful: Successfully update about medicine to the site. Add a new medicine on the site with details or update any information such as the recent price of the product. Delete a medicine from the list. 
1. Unsuccessful: Due to a network work error admin can be unable to log in.
1. Exception: Logged out from the site carefully.

## Title: Update Doctor List
**Actor:** Admin
### Scenario:
1.   Admin can view the Admin Dashboard page.
1.   In the admin dashboard, there will be an option name Doctor List where the admin needs to enter the Department name of Doctors, Doctor Name, Address, Phone Number, Available Time, and mail address to add a medicine successfully into the list.
1.  Admin can modify any information regards Doctors and their details.
1.   Admin can also delete information about a doctor from the list by selecting the Delete Doctor option from the Admin Dashboard.
1.  Admin can update this list at any time.  
### Exception:
1. Required page not found.
1.  No database connection.
1.  Emergency case.
1.  Not available in slot time.
### Precondition:
1.  The admin must have an internet connection.
1.  Admin must have login id and password.
1.  Doctors are available in service.
1.  Doctor lists are up to date regularly.



### Postcondition:
1. Successful: Successfully update about doctor information to the site. Add a new doctor on the site with details or update any information such as timing or contact details. Delete a name from the list. 
1. Unsuccessful: Due to a network work error admin can be unable to log in.
1. Exception: Logged out from the site carefully.

## Title: Update Blood Donor List

**Actor:** Admin

### Scenario:
 1. Admin can view the Admin Dashboard page.
1.  In the admin dashboard, there will be an option name Blood Donor List where the admin needs to enter the name of Donors, Age, Blood Group, Address, Phone Number, and mail address to add a donor successfully into the list.
1.  Admin can modify any information regards any Donors and their details.
1.  Admin can also delete information about a donor from the list by selecting the delete Donor option from the Admin Dashboard.
1. Admin can update this list at any time.  
### Exception:
 1. Required page not found.
1.  No database connection.
1.  Emergency case.
1. Rare Blood Group.
### Precondition:
1. The admin must have an internet connection.
1.  Admin must have login id and password.
1.  The donor is ready to donate
1.  The donor list is up to date regularly.

### Postcondition:
1. Successful: Successfully update about donor information to the site. Add a new donor to the site with details or update any information such as contact details or quantity. Delete a donor name from the list. 
1. Unsuccessful: Due to a network work error admin can be unable to log in.
1. Exception: Logged out from the site carefully.

