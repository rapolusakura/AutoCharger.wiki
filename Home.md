# AutoCharger
AutoCharger allows users to schedule Venmo charges and payments to automatically pay friends. 
​
## Audience
Anyone who has to regularly make a payment (e.g. rent) can use this app to automate their payments/charges. Currently users have to manually go through Venmo and make the same charge/payment each time a regularly occuring event comes up. This app will make it more convenient to get/pay money. 
​
## Experience
A user opens the app and they are directed to a tab where they can select the regularity of an event, choose the user, the amount of the charge/payment, and the message. They can also view existing scheduled events and modify them. 
​
# Technical
## Models

### Payment struct 
- message: String
- amount: Double
- date: Date() 
- sender: User
- receipient: User

### Charge struct 
​- message: String
- amount: Double
- date: Date() 
- sender: User
- receipient: User

### User class
- username: String
- payments: [Payment]
- charges: [Charge] 
- friends: [User] 

## Views
- Payment/charge display
- Create new scheduled event display 
​
## Controllers
​- Main page: display upcoming charges/payments
- Payments page: display list of payments and transaction history
- Charges page: display list of charges and transaction history 
- Create new: allows user to create a new scheduled event 

## Other
- Venmo iOS SDK 
- Firebase (service layer for the firebase storage?) 
​
# Weekly Milestone
## Week 4 - Usable Build
- connect app to Venmo 
- have the ability to create a scheduled event
- display a list of a user's scheduled events (including payments and charges) 
​
## Week 5 - Finish Features
- store all of the data in Firebase 
- allow users to connect and agree to pay each other at a certain time (mutual consent required) to make it completely automatic 
​
## Week 6 - Polish
- create a nice UI
- efficient and intuitive design 