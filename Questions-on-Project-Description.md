# Questions with No Answers

None

# Questions with Answers

1. Does system will make predictions about trading equipment or only users? 

`No. System won't make predictions about trading equipment. User will choose one of two options to predict on trading equipment: increases or decreases. It shall be daily and it should be weekly. But on trading equipment's page, there must be a section which shows average of predictions. For example, if 500 user voted "will increase" and 500 voted "will decrease", there should write "probability of increase is %50 and probability of decrease is %50" `

2. Shall system support 'accept follow request' feature for private user profiles? 

`Yes. Articles and comments of a private user won't be visible to users who don't follow them. Yet, private users' prediction success rate is a public information on their profile. When you follow a user, you get a notification when that user writes an article or a comment. You don't have to implement a feed.` 

3. Which entity creates economic events? 

`Economic events are not news, they are pre-planned events with numeric results. Events can be extracted from a 3rd party application. An example event: Merkez Bankası 6 Mart'ta kurul toplayacak ve faiz kararı verilecek. Önceki toplantılarda %24 kararına varılmıştı.`  

4. Does chasing economic events mean following events and adding economic events to "My Events"? 

`No. When event occurs, send a notification if user is following the event.`

5. What kind of information is needed for signing in a trader user? 

`Name or email + password, afterwards an email verification would be good.`

6. Does a user is allowed to remove a trading equipment from their portfolio? 

`Yes.`

7. Does system support an empty portfolio? 

`Yes.`

8. What are the required sign up information for trader users?

`All necessary fields for basic user + TC Identity Number + IBAN.`

9. What should be the method of authenticating users? The first method that comes to one's mind is using passwords, but there is no mention of passwords in the document. And if we are to use passwords, what about the strength requirements? How should the user sign in, email + password or user name + password? 

`Use passwords for authentication. Email + password or user name + password, you can choose. Strength requirements: don't let it be their birthday, minimum of 8 characters, should have at least one upper case letter, one lower case letter and one number.`

10. Should there be a way of recovering your account? Such as security questions or password resetting emails. 

`There should be a way to recover.`

11. Which currencies should be available on the platform? Should there be a way of adding new currencies (for example, using an "admin" account)? 

`10 types of commodity and 25 types of currency is enough. If you implement it this way, you don't have to add 'add new currency' feature.`

12. How should the user select their account type while signing up? Are they allowed to change it later? 

`Yes, users are allowed to change their user type. A basic user can upgrade to a trader.`

13. Are there any requirements about allowed characters in the name etc provided while signing up? Is English the language of the application? Is English alphabet is enough?

`Application language is English but system shall support turkish characters as well as english characters.` 

14. Should users be able to change their name, email etc? 

`Email can't be changed but name can change, depends on your design choice.`

15. Should there be an option “keep me logged in?” when signing in? After how long should the user be logged out automatically, e.g. for security reasons?

`1 minute or 5 minutes, depends on your design choice.`

16. What does it mean to "specify location on Google Maps"? Is it by providing the location share link available on Google Maps, or by actually "using" the map on the sign up form? If it is the latter, how should the user interact with the map (for example, frame in Web app, new screen in mobile)? 

`For web, user chooses their location on Google Maps manually. For mobile, user chooses "share your location" option and Google Maps automatically locates the user.`

17. Is user able to make a change in profit/loss section? 

`Of course. A new investment can be added manually by the user.`

18. What are the communication channels for users other than articles and comments. Is there a messaging system?

`No, messaging system is not a requirement. It is up to you.`

19. Can users comment on events and portfolios? What can they comment on exactly?

`They must comment on trading equipments, articles. Commenting on an event is optional. Portfolio mustn't be commented on.`

20. Is the platform just a connection between trade equipment providers and who requests them, or should it also provide trade equipments?

`It is just an interconnection between providers and who requests.`