# Software Requirements Specification for SURAKSHA E-Health Care

## Prepared by

1.  Raiyan Rafsan -         1921244042
2.  Sunjid Rahman -         1821899642
3.  Komol Nath -            1912678642
4.  Mritunjoy Chakraborty - 1911943042

## Revision History
*   ###  Revision       Date	        Authors
*        1	     10/11/2021	      Raiyan Rafsan 
*        2	     17/11/2021	      Sunjid Rahman
*        3	     15/11/2021	      Mritunjoy Chakraborty
*        4           26/11/2021       Komol Nath
 


# 1. **Introduction**
### _1.1	Purpose_
"Suraksha," an online healthcare system, makes patient management easier and more efficient. Some online appointment scheduling systems include patient health record management as part of the packages. The company can develop a single location where patients' data can be saved, updated, managed, and analyzed.


### 1.2	**Intended Audience and Reading Suggestions**
1.	Simplify and Increase Patient Bookings. 
2.	 Empower Patients to Live a Healthier Lifestyle. 
3.	 Centralize Information for Better Management, Storage, and Access. 
4.	 Create and Implement Personalized Patient Journeys. 
5.	Share Patient Information Easily Across Multiple Platforms. 
6.	 Facilitate Patient Care Continuity.
7.	 Simplify and Increase Patient Bookings of Empower Patients to Live a Healthier Lifestyle.


### 1.3	Product Scope

**_“SURAKSHA”_** is an online-based E-Health Care Service by which people can get easily medical services such as Telemedicine, Doctor's appointments, (Both Online and Offline) Blood Bank, and Lastly Medicine Bank. This is achieved by using web-based applications including Modern Medical Informatics Services which are easier, faster, and less expensive. Our E-Pharm system will provide an online based medicine delivery service. 


#  2.	Overall Description

## 2.1	User Classes and Characteristics
By User Login, anyone can enter into the website for getting any kind of medical service. Users can view the doctor list and make an appointment with the doctor as well as he/she can get telemedicine service through it (enlisted doctors who are). Also, users can order medicine through this website. Also in an emergency, he/she can search for blood to our Blood Bank. 


## 2.2	Operating Environment
As it is a web application, so the whole system will be working on the software platform. Users can access through internet and get our services by using their own unique id.
 
## 2.3	Design and Implementation Constraints
1. System is wirelessly networked with an encryption
2. System is only accessible within the E-Health care premises only.
3. Database is password protected.
4. Should use less RAM and processing power.
5. Each user should have an individual ID and password.
6. Only the administrator can access the whole system.

## 2.4	Assumptions and Dependencies

1. Each user must have a valid user id and password

2. Server must be running for the system to function
 
3. Users must log in to the system to access any record
 
4. Only the Admin can delete records


#  3.	System Features
## 3.1 Functional Requirements

## 1. As a user, I want to create a profile and login to the system so that I can use the platform. 
### Confirmation: 
*  Users can create a profile by using their name, email address, phone 
* number, blood group, age and password. 
* A registered account login to the system by using email address and 
* password. 
*  By using one email address, user can create only one account. 
 ## 2. As a user, I want to order medicine in online. 
### Confirmation: 
 * User has to search for medicines from online shop. 
*  User can view the medicine price. 
*  If the medicines are available then they can select and add these medicines in the cart. 
*  After adding medicines into the cart to confirm their order, they have to give email, phone number and mailing address for delivered the medicine. 
## 3. As a user, I want to make appointment to the doctor. 
### Confirmation: 
 * User can see the doctor list into the system. 
*  They can see which doctor is available on which day. 
*  They can search the doctor by using doctor name or department. 
*  They can make appointment as per their requirement. 
*  They will be notified through a mail before the appointment day. 
## 4. As a user, I want to donate/request for blood from the system. 
### Confirmation: 
 * User can see the blood donor list into the system. 
*  They can contact with blood donors and then they can request for blood. 
 * Also user can request for donor by sending an email. 
## 5. As an admin, I want to login into the system. 
### Confirmation: 
 * Admin can login to the system by using admin id and password. 
*  Admin can see the doctor list, medicine list, blood donor list. 
*  Also admin can see the admin request page. 
*  Admin can verify by seeing admin request page. 
## 6. As an admin, I want to update the doctor list. 
### Confirmation: 
*  Admin can see the doctor list. 
*  If any doctor wants to register to the website then they can request through mail and then admin can add their profile to the system. 
*  They can update the doctor list. 
*  They also can delete the any information. 
## 7. As an admin, I want to update the medicine list. 
### Confirmation: 
*  Admin can see the medicine list. 
*  They can add the new medicine into the medicine list. 
*  They can update the medicine price into the list. 
*  Medicine list will be updated through the generic name of the medicine. 
## 8. As an admin, I want to update the blood donor list. 
### Confirmation:
 * Admin can see the blood donor list. 
*  They can add the new donor into the donor list. 
*  They also can delete the donor from the list. 
 
## 9. As an admin, I want to see the ordered medicine list. 
### Confirmation: 
 * Admin can receive the medicine order list by one by one user. 
*  They can delete the order if they can see any medicines are not available in the shop.
# System Feature 2 (and so on)

## 4.Other Nonfunctional Requirements

## 4.1	Performance Requirements

1. After reviewing the patient details and other information, the system will respond within one second.
2. Capacity-The system must support 1000 people at a time
3. User interface- The user interface screen will respond within 5 seconds.
4.  Conformity– The system must conform to the Microsoft accessibility.

## 4.2	Safety Requirements

If a catastrophic failure, such as a disk crash, causes extensive damage to a large portion of the database, the recovery method restores a previous copy of the database that was backed up to archival storage and reconstructs a more current state by reapplying or redoing committed transaction operations from the backed-up log, up to the time of failure.

## 4.3	Security Requirements

All administrative and data input operators have unique logins, so the system can tell who is currently logged in. No intruders are allowed except system administrators, and no one can edit records or sensitive data.

## 4.4	Software Quality Attributes

* AVAILABILITY: The system must be operational at all times.
*  CORRECTNESS:  A bug-free software that meets the client's exact needs and expectations.
*  MAINTAINABILITY: The ability to maintain, modify, and update information in order to correct system faults.
* USABILITY: Software can be used again and again without distortion.
*  ACCESSIBILITY: The administrator and many other users can access the system but the access level is controlled for each user according to their work scope.
 

