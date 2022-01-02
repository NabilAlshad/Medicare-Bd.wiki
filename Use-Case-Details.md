# Use Case Details

# 1.Title: Registration/Sign up
## Actor: Doctor, Patient, Admin, Service Provider
### Scenario:
* Doctor can view the sign up page.
* Doctor has to put his/her name, contact number, email id and password.
* Users can view the sign up page.
* Users have to put their name, contact number, email id and password.
* Admin can view the sign up page.
* Admin has to put their name, contact number, email id and password.
### Exception:
* Identifying the same name user and show a message to have a unique username.
### Precondition:
* Doctors have a device with internet connectivity.
* Users have a device with internet connectivity.
Users are familiar with web browsing and can interact with websites.
### Postcondition:
* Successful: Doctors, Users, Admin sign up to the site.
* Unsuccessful: Due to network error or internet connectivity 
* Exception: same name users will see a message to choose a unique name for signing up.

# 2.Title: Log in
## Actor: Doctor, Patient, Service Provider,Admin
### Scenario:
* Doctor can view the login page.
* Doctor has to give his username and password.
* Users can view the login page.
* User has to give his username and password.
* Admin can view the login page.
* Admin has to give his username and password.
### Exception:
* Identifying non-registered users & redirecting them to the register/sign up page.
* Log in input error.
### Precondition:
* Doctors have a device with internet connectivity.
* Users have a device with internet connectivity.
* Admin has a device with internet connectivity.
* Doctors are registered.
* Users are registered.
* Admin is registered.
### Postcondition:
* Successful: Doctors, Users and Admin login to the site.
* Unsuccessful: Due to network error or internet connectivity or wrong username or password users, doctors and admin are unable to log in.
* Exception: Unregistered users should be sent to the registration page.


# 3.Title: Payment System
## Actor:  user 
### Scenario: 
* Doctor or Patients, Service provider can check their balance in payment window
* The patient can see the option of sending money. 
* After confirmation of appointment Schedule, Patient must be pay to the doctor.
* Doctors and Service provider can receive payment through Stripe in the payment window.
* After getting the Emergency Services, patient must be pay for this.

### Exception: 
* User Input error.
* Stay in the same page if possible.
* If admin is not active on online then he/she cannot update the information.
### Precondition: 
* User must have the valid account in Stripe.
* User must be login in the system.
* User must have a confirmation message to pay for the services.
* User must have strong internet connection for video meeting
* User must have the sufficient balance to pay for these services.
### Postcondition:
* Successful: Users can send and receive the payment through the stripe in payment option.
* Unsuccessful: Due to lacking of information or Invalid information of card’s, users can’t send or receive money through this option.
* Exception: Stay in the same page if possible and try again.



# 4.	Title: Live Video Meeting 
## Actor: User 
### Scenario:
* Patient can get a video meeting link via e-mail.
* Patient can response the email and can set his/her preferable time according to appointment schedule for the meeting.
* Patient will show his/her health-related problem over the video call.
### Exception:
* The user’s and doctor’s activity may be interrupted due to poor network.
* E-mail can store in spam.
### Precondition:
* Patient must have the valid email id
* Patient must be login with the system as a patient 
* Patient must have an appointment scheduled with the doctor.
* Patient must have strong internet connection for video meeting
* Patient must be used the device which has a camera.
### Postcondition:
* Successful: The user can get the meeting link and contact the doctor successfully in live video meetings.
* Unsuccessful: User can’t get the meeting link and sends a message to wait for a minute.
* Exception: Handling too many users' requests at the same time can slow down the server.


# 5. Title: Oxygen service
## Actor:  user
### Scenario: 
* User has put his/her name, age, contact number and house address to request an oxygen service.
* User will be able to see if the oxygen service is available or not.
* User can view oxygen service details.
* User can request more oxygen service reservations.
### Exception: 
* Handling an excessive number of user requests at once can cause the server to slow down.
### Precondition:
* Patient has a device with internet connectivity.
* Patients are familiar with web browsing.
* Patients are registered.
* Patients are logged in.
* Patient has the service provider's contact number.
### Postcondition:
* Successful: Users can get the Oxygen services.
* Unsuccessful: Due to network error or heavy traffic, users can’t contact the service providers.
* Exception: Stay on the same page if possible.

# 6.Title: Blood Bank Service.
## Actor: User
### Scenario:
* User has to put his/her name, age, blood group, contact number, email id, and address to request for blood.
* User can search for blood by blood group to check it’s available or not. 
### Exception:
* Too many server requests are not controllable for the server.
* Too many users at the same time can cause server traffic.
### Precondition:
* Users have devices that support internet service.
* Users have an internet connection.
* Users are familiar with web browsing and can interact with websites.
* User has to register on the system.
* User has to log into the system for requesting or donating blood.
### Postcondition:
* Successful: User can request blood successfully.
* Unsuccessful: Due to too many server requests, sometimes users can’t request blood. User can see an error message and the system are asking for a try again.
* Exception: Stay on the same page if possible.


# 7. Medical-Healthcare Newsfeed.
## Actor: Healthcare system
### Scenario:
* The System’s Feed will provide health-related news all over the world.
* System shows news data from a database that is already stored in MongoDB.
* System can provide proper medical and healthcare news to spread awareness.

### Exception:
* Server is down and returning 404, database is down by handling frequent GET requests.
* Website frontend CSS issue for not aligning newsfeed properly.

### Precondition:
* System needs to be up and running.
* Database has a low request at a time to handle
* High internet connection is necessary.

### Postcondition:
* Successful: The system can show news daily basis.
* Unsuccessful: The system cannot properly show newsfeed to the general people and patients.
* Exception: System Service hanged and cannot perform GET request.

# 8. Ambulance Booking and Availability Check.
## Actor: Patient
### Scenario:
* Registered Patients can check ambulance availability.
* Patient can request an emergency healthcare ambulance service.
* Patient can book ambulance service for patients.

### Exception:
* Too many server requests at a time.
* Requested ambulances are not available.
* Patient gave wrong info or address.

### Precondition:
* Patient must need to register before making a request or book.
* Patient needs to check availability before making the request.
* Patient needs to have an internet connection.
* Patients are familiar with web browsing and can interact with the website.

### Postcondition:
* Successful: Patient can book for an ambulance service.
* Unsuccessful: Patient cannot access ambulance availability list on the portal.
* Exception: Stay on the same page if possible.


# 9. Patient Appointment.
## Actor: Patient
### Scenario:
* Patients can log in to the portal.
* Patient can check for his/her appropriate conditional doctor.
* Patient makes an appointment request to a corresponding doctor.

### Exception:
* Server returning 404 messages because of heavy traffic.
* Corresponding doctors are not available.
* Patient's preferred time is not the same as healthcare doctor time.
* Patient cannot make an appointment due to database issue

### Precondition:
* Patient needs to have an internet connection.
* Patients have devices that support web browsers and JavaScript enabled.
* Patients need to be logged in before requesting an appointment.
* Patients need to search for the time, doctors or check the available doctor list.

### Postcondition:
* Successful: Patient successfully makes an appointment.
* Unsuccessful: The patient can access the web portal and fail to submit the request.
* Exception: Stay in the portal but cannot make a request.

# 10. Title: Patient portal
## Actor:  User
### Scenario: 
* The user has to put a name, email id, password, address, contact number, category.
* After confirmation of login, users can view their particular services. 
* Users can Check the doctor list and can search doctors by their needs.
* Users can get prescription services.
* Users can take the appointment schedules.
* Users can view the newsfeed where they can get the recently health-related issues.
* After confirmation of the appointment, the scheduled patient can send payment through the stripe.

### Exception:
* User Input error.
* Stay on the same page if possible.
* Too many servers' request for taking appointments is not controllable for the server.
### Precondition:
* User must have an account with the system.
* User must have an internet connection.
* User must have the proper knowledge about how to use web applications.

### Postcondition:
* Successful: Users can view all the activities on this page.
* Unsuccessful: User can’t log in to doctor portal and showing an error message.
* Exception: Stay on the same page if possible.

# 11.Title: Admin Panel
## Actor:  user
### Scenario:
* Admin can update information regarding doctors, and the service system as well as they can view the whole system.
* Admin can make anyone as admin. 
* After login as admin, they can View whole profile. 
* Admin can update doctor information such as list of specialist doctors and they will enter the new information. This information then replaces the old information with the database.
* Admin can view the amount of oxygen, available blood group, available ambulance and available medicine services.
* Admin can see the profile of service providers. 
### Exception: 
* User Input error.
* Too much user at a time can make the server down.
* User must be active in online and update all the information regularly otherwise the system will not run smoothly.
### Precondition:
* User must have an account with the system.
* User must have an internet connection.
* User must have the proper knowledge about how to run web applications.

### Postcondition:

* Successful: User can view all the activities of this page.
* Unsuccessful: User can’t login in admin portal and showing error message.
* Exception: Stay in the same page if possible.

# 12.Title: Prescription Service
## Actor:  User
### Scenario:
* User has put his/her name, contact number and medicine details to send prescription details to a patient.
* User can create and update the previous prescription.
* User send the prescription pdf to the patient.
### Exception:
* User Input error.
* Stay in the same page if possible.

### Precondition:
* For sending prescription pdf to the patient, patient must have an appointment setup with that doctor.
* User must be login with the system.
* For sending the prescription to the patient user must have the full information about the patient 
### Postcondition:
* Successful: User can get the Prescription PDF.
* Unsuccessful: User can’t get the Prescription PDF and showing error message 
* Exception: Stay in the same page if possible.

# 13.Title: Doctor panel
## Actor:  User
### Scenario: 
* User has to put name, email id, password, address, contact number, category.
* After confirmation of login, users can view their particular services. 
* User can update and delete their information.
* User can provide prescription services and can update previous prescriptions.
* User can view the appointment schedules.
* After confirmation of appointment schedule doctor can receive payment through the stripe.
### Exception:
* User Input error.
* Too much patient in a day can cause time miss management.
* User must be active in online and update his schedules regularly otherwise patient can’t get proper information for taking appointment.
### Precondition:
* User must have an account with the system.
* User must have an internet connection.
* User must have the proper knowledge about how to run web applications.
### Postcondition:
* Successful: User can view all the activities of this page.
* Unsuccessful: User can’t login in doctor portal and showing error message.
* Exception: Stay in the same page if possible.

# 14.Title: Medicine service
## Actor: User 
### Scenario:
* User has to put name, email id, password, address, contact number, category.
* User have to put the medicine name to search for similar medicine.
* User can buy medicine through the payment option.
* User can view the medicine indication.
* User can view the medicine price.
### Exception:
* User Input error.
* Too much user at a time can make the server down.
### Precondition:
* User must have an account with the system.
* User must have an internet connection.
* User must have the proper knowledge about how to run web applications.
* User must have the sufficient balance to buy a medicine.
### Postcondition:
* Successful: User can view all the activities of this page and can buy medicine.
* Unsuccessful: User can’t login in patient panel and can’t go through this page as well as showing an error message.
* Exception: Stay in the same page if possible.

# 15.Title: Ratings for on Demand Doctors
## Actor: User
### Scenario:
* Users can look up for ratings for top recommended doctors who are rated by the users.
* Users can rate the doctor according to their experience with the doctor.
* The site uses a 5-point rating system.
### Exception:
* To see the ratings user has to login at first.
### Precondition:
* Users have devices that support internet service.
*Users have internet connection.
*User has to log into the system.
### Postcondition:
* Successful: User can see ratings and give ratings for recommended doctors.
* Unsuccessful: without login user can’t see the ratings.
* Exception: for seeing ratings login is a must.




