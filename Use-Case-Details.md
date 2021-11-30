# Use Case Details

# 1.Title: Registration/Sign up
## Actor: Doctor, User, Admin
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
## Actor: Doctor, User, Hospital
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
* Patient must be login with the system as patient 
* Patient must have an appointment schedule with the doctor.
* Patient must have strong internet connection for video meeting
* Patient must be used the device which have camera.
### Postcondition:
* Successful: User can get the meeting link and contact with the doctor successfully in live video meeting.
* Unsuccessful: User can’t get the meeting link and sending a message to wait for a minute.
* Exception: Handling too many users request at the same time can slow down server.


# 5.Title: Oxygen service
## Actor:  user
### Scenario: 
* User has put his/her name, age, contact number and house address to request an oxygen service.
* User will be able to see if the oxygen service is available or not.
* User can view oxygen service details.
* User can request for more oxygen service reservation.
### Exception: 
* Handling an excessive number of user requests at once can cause the server to slow down.
### Precondition:
* Patient have a device with internet connectivity.
* Patient are familiar with web browsing.
* Patient are registered.
* Patient are logged in.
* Patient have the service providers contact number.
### Postcondition:
* Successful: Users can get the Oxygen services.
* Unsuccessful: Due to network error or heavy traffic, users can’t contact the service providers.
* Exception: Stay in the same page if possible.

# 6.Title: Blood Bank Service.
## Actor: User
### Scenario:
* User has to put his/her name, age, blood group, contact number, email id and address to request for blood.
* User can search for blood by blood group to check it’s available or not. 
### Exception:
* Too many server requests are not controllable for the server.
* Too much user at a same time can cause server traffic.
### Precondition:
* Users have devices that support internet service.
* Users have internet connection.
* Users are familiar with web browsing and can interact with website.
* User has to register on the system.
* User has to log into the system for requesting or donating blood.
### ## Postcondition:
* Successful: User can request for blood successfully.
* Unsuccessful: Due to too many serve r requests, sometime user can’t request for blood. User can see an error message and system are asking for try again.
* Exception: Stay in the same page if possible.

# 7.Title: Ratings for on Demand Doctors
## Actor: User
### Scenario:
* Users can look up for ratings for top recommended doctors who are rated by the users.
* Users can rate the doctor according to their experience with the doctor.
* The site uses a 5-point rating system.
### Exception:
* To see the ratings user has to login at first.
### Precondition:
* Users have devices that support internet service.
* Users have internet connection.
* User has to log into the system.
### Postcondition:
* Successful: User can see ratings and give ratings for recommended doctors.
* Unsuccessful: without login user can’t see the ratings.
* Exception: for seeing ratings login is a must.



