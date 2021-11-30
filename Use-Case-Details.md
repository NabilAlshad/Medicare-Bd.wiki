# Use Case Details

# 1.Title: Payment System
## Actor:  user 
## Scenario: 
1.	Doctor or Patients, Service provider can check their balance in payment window
2.	The patient can see the option of sending money. 
3.	After confirmation of appointment Schedule, Patient must be pay to the doctor.
4.	Doctors and Service provider can receive payment through Stripe in the payment window.
5.	After getting the Emergency Services, patient must be pay for this.

## Exception: 
1.User Input error.
2. Stay in the same page if possible.
3.If admin is not active on online then he/she cannot update the information.
## Precondition: 
1.	User must have the valid account in Stripe.
2.	User must be login in the system.
3.	User must have a confirmation message to pay for the services.
4.	User must have strong internet connection for video meeting
5.	User must have the sufficient balance to pay for these services.
## Postcondition:
1. Successful: Users can send and receive the payment through the stripe in payment option.
2.Unsuccessful: Due to lacking of information or Invalid information of card’s, users can’t send or receive money through this option.
     3. Exception: Stay in the same page if possible and try again.



# 2.	Title: Live Video Meeting 
## Actor: User 
### Scenario:
1.	Patient can get a video meeting link via e-mail.
2.	Patient can response the email and can set his/her preferable time according to appointment schedule for the meeting.
3.	Patient will show his/her health-related problem over the video call.
### Exception:
1.	The user’s and doctor’s activity may be interrupted due to poor network.
2.	E-mail can store in spam.
### Precondition:
1.	Patient must have the valid email id
2.	Patient must be login with the system as patient 
3.	Patient must have an appointment schedule with the doctor.
4.	Patient must have strong internet connection for video meeting
5.	Patient must be used the device which have camera.
### Postcondition:
1.	Successful: User can get the meeting link and contact with the doctor successfully in live video meeting.
2.	Unsuccessful: User can’t get the meeting link and sending a message to wait for a minute.
3.	Exception: Handling too many users request at the same time can slow down server.


# 3.Title: Oxygen service
## Actor:  user
### Scenario: 
1.	User has put his/her name, age, contact number and house address to request an oxygen service.
2.	User will be able to see if the oxygen service is available or not.
3.	User can view oxygen service details.
4.	User can request for more oxygen service reservation.
### Exception: 
Handling an excessive number of user requests at once can cause the server to slow down.
### Precondition:
1.	 Patient have a device with internet connectivity.
2.	Patient are familiar with web browsing.
3.	Patient are registered.
4.	Patient are logged in.
5.	Patient have the service providers contact number.
### Postcondition:
1.	Successful: Users can get the Oxygen services.
2.	Unsuccessful: Due to network error or heavy traffic, users can’t contact the service providers.
3.	Exception: Stay in the same page if possible.
