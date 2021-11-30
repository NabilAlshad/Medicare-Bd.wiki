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
