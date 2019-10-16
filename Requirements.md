# Glossary

 **User**: A person who is signed into the system. User's activities vary accordingly to its registration status.

 **Guest**: A person who is not signed in to the system, allowed to view price of a trading equipment, read user comments
about trading equipment and see articles and annotations on them written by users.

 **Account**: A property which every user who signed-up to the system owns and which links users to the Trader, allowing them to use the following functionalities of the system : Signing in, giving buy orders, creating and editing their own 
portfolio, annotating, commenting, setting alerts, receiving notifications, following economic events, investing
on trading equipments, searching users or trading equipments and filtering the search results, viewing articles. Given list of functions may vary due to
the user's Account type. Account type (basic or trader) can be changed at any time.

 **Basic Account, Basic User**: A registered user of Trader system, which can use fundamental functions of the application, namely: learning their profit/loss state according to their investments done manually, commenting on articles
and trading equipments, annotating articles, filtering and following economic events, viewing articles. Alias, basic users can benefit from
all the functionalities that Trader users have, except investing directly on trading equipment through our service. Basic user can upgrade to Trader user.

 **Trading Account, Trading User** : Users registered to the system, who are able to invest in any trading equipment and
have all the rights given to the basic users, additionally. Trader user can downgrade to Basic user.

 **Google Maps**: A service used to retrieve location information. In order to register, users should specify their location
on Google Maps API provided to the application.

 **Trading Equipment** : Materials that can be interacted with various ways such as
trading, commenting, rating, setting alerts. Indices, stocks, ETFs, commodities, currencies, funds, 
bonds and cryptocurrencies are examples.

 **Buy Order**: Command given by the trading users, in order to invest on a specific trading equipment at a 
specific price.

 **Recommendation system**: A system that recommends articles or
trading equipment to the users based on their histories.

 **Portfolio**: A user feature that enables tracking the changes in the trading equipment they are interested in.

 **Alert**: A user feature that enables them to be notified about trading equipments which are indices, stocks, ETFs, commodities, currencies, funds, bonds, and cryptocurrencies; when these equipments' selling or buying price reaches above or below some predefined threshold.

 **Notification**: A system feature that gives information to users in accordance with their alerts and gives information about users they follow, if they write an article, make a comment or annotate an article.

 **Economic Events**: A user feature in the "Events" section which has different significance levels (e.g., one star, two stars, three stars) and filterable by users considering their significance level and country base. 

 **Annotation**: A note that is added to a certain part of an article. Users can annotate only on articles. Although trading users and basic users can make and read annotations, guest users can only read them.

**Comment**: A written remark of idea or expression. Users can comment on trading equipment and user articles. Although trading users and basic users can both make and read the comments, guest users can only read them.

 **Sign-up**: Process which should register the customers into the Trader system. Users are expected to provide
information depending on their preference of user type. In order to sign-up, basic users should provide their name, surname, e-mail address and location whereas trader users should provide their name, surname, e-mail address, location, id number and IBAN.



# Project Requirements
## 1. Functional Requirements
### 1.1. User Requirements
#### 1.1.1. Guests
- **1.1.1.1.** The system shall allow the guests to view the price of any trading equipment.
- **1.1.1.2.** The system shall allow the guests to read user comments about trading equipment.
- **1.1.1.3.** The system shall allow the guests to view articles and annotations in articles.
#### 1.1.2. User Authentication and Account Management
##### 1.1.2.1. Sign Up
- **1.1.2.1.1.** The system shall allow the user accounts to be either "basic" type or "trader" type.
- **1.1.2.1.2.** The system shall require the user to provide their name, surname, e-mail address and location to be able to create a **basic** account.
- **1.1.2.1.3.** The system shall require the user to provide their name, surname, e-mail address, location, id number and IBAN to be able to create a **trader** account.
- **1.1.2.1.4.** The system, when it requires the user to provide their location, shall require the user to provide it using Google Maps.
- **1.1.2.1.5.** The system should allow the user to use their Google account to provide the necessary sign up information which are available in their Google account and require the rest of the necessary information to be input using text.
- **1.1.2.1.6.** The system shall obtain the necessary sign up information using text inputs, unless otherwise specified.
- **1.1.2.1.7.** The system shall allow users to change their account type when necessary information is provided. Trader user can downgrade to Basic user and Basic user can upgrade to Trader user.
##### 1.1.2.2. Sign In
- **1.1.2.2.1.** The system shall allow users to sign in only using their Google accounts or by providing the necessary sign in information, user name and password.

#### 1.1.3. Trading
- **1.1.3.1.** The system shall, for the trading users, have a "My Investments" section which shall have the functionalities specified here (1.1.3).
- **1.1.3.2.** The system shall allow the trading users to invest on any trading equipment.
- **1.1.3.3.** The system shall allow the trading users to make a buy order for a specified rate.
- **1.1.3.4.** The system shall allow the trading users to set stop/loss limits.

#### 1.1.4. Tracking
- **1.1.4.1.** The system shall provide each user with a "Profit/Loss" section that is private to the respective users, and this section shall have the functionalities specified here (1.1.4).
- **1.1.4.2.** The system shall show both basic and trading users their profit/loss amount, in terms of the currency they choose, by the user manually entering their investments.
- **1.1.4.3.** The system shall show trading users their profit/loss amount, in terms of the currency they choose, by the user's trading history on the system.

#### 1.1.5. Comments
- **1.1.5.1.** The system shall allow users to comment and annotate on articles.
- **1.1.5.2.** The system shall allow users to comment on trading equipment.


### 1.2. System Requirements
#### 1.2.1. Search

- **1.2.1.1.** System shall support searching for users and trading equipments considering all information available and filtering the search results.
- **1.2.1.2.** System shall support semantic search.
- **1.2.1.3.** System shall support location based search.
#### 1.2.2. Recommendation

- System shall have a recommendation system that recommends articles or trading equipments to users based on their history (what they already follow).
#### 1.2.3. Ranking

- **1.2.3.1.** System shall allow traders to rank others idea.

#### 1.2.4. Trading Equipments

- **1.2.4.1.** System shall allow traders to trade indices, stocks, ETFs, commodities, currencies, funds, bonds, and cryptocurrencies.
- **1.2.4.2.** Each trading equipment shall include many functionalities, including but not limited to: the previous close, percentage change with the previous close, amount change with the previous close, day’s range, and moving averages.
#### 1.2.5. Communication

- **1.2.5.1.** System shall allow users to follow other users and trading equipments.
- **1.2.5.2.** System shall allow users to share their ideas as articles.
- **1.2.5.3.** System shall allow users to comment and rate ideas of other users.
- **1.2.5.4.** System shall allow users to comment about trading equipment.
#### 1.2.6. Profit

- **1.2.6.1.** System shall have a Profit/Loss section for each user.
- **1.2.6.2.** This section should be private for each user.
- **1.2.6.3.** System shall allow basic users to see their profit/loss amount in terms of the currency they
choose by manually entering their investments.
- **1.2.6.4.** System shall allow trading users to see their profit/loss amount in terms of the currency they
choose by both manually entering their investments and using the investments they made in the Traders Platform.


#### 1.2.7. Portfolio

- **1.2.7.1.** System shall ensure each user has at least one portfolio.
- **1.2.7.2.** Portfolios shall be able to renamed, edited, shared and followed (if already shared).
- **1.2.7.3.** System shall allow users to add any trading equipment to their portfolios. 

#### 1.2.8. Notifications

- **1.2.8.1.** System shall allow users to set alerts for certain levels of trading equipment.
- **1.2.8.2.** System shall notify users in accordance with their alerts.

#### 1.2.9. Account

- **1.2.9.1.** System shall be provided necessary information for signing up. (Basic users are expected to provide their name, surname, e-mail address, and location.)
- **1.2.9.2.** System shall have specific location of users on Google Maps. 
- **1.2.9.3.** System should use Google account to retrieve necessary information for signing up/in.
- **1.2.9.4.** System shall offer basic functionality to users after signing in and validating their e-mail address.

#### 1.2.10. Event

- **1.2.10.1.** System shall have events section for users which contains economic events. 
- **1.2.10.2.** Events shall have significance level and country base properties.
- **1.2.10.3.** Events shall be able to searched, filtered and chased. 

#### 1.2.11. Deployment

- **1.2.11.1.** System shall be able to handle native web and native mobile (Android) clients. (Hybrid applications are not allowed.)
- **1.2.11.2.** System shall be deployable on a remote and manually configurable server. (Amazon EC2 or Digital Ocean are strongly recommended.)
#### 1.2.12. Standards

- **1.2.12.1.** System shall support W3C Web Annotation Data Model.
- **1.2.12.2.** System shall follow W3C Web Annotation Protocol.
- **1.2.12.3.** System shall follow the standards introduced by the World Wide Web Consortium (W3C).

#### 1.2.13. Ethics and Legal

- **1.2.13.1.** System shall handle personal information, contact information, copyrighted contents and license issues according to legal requirements.

## 2. Non-Functional Requirements
### 2.1. Accessibility
- **2.1.1.** The system shall be accessible on Android and Web.
- **2.1.2.** The system shall be compatible with at least Chrome 70, Firefox 64, IE 11 or higher version.
- **2.1.3.** The system shall be compatible with Android 5.1 or higher version.
- **2.1.4.** The system shall have responsive UI for different screen resolutions for both Android devices and web browsers.
### 2.2. Availability
- **2.2.1.** The system shall have at least 97% uptime. (Except during maintenance or unexpected errors)
- **2.2.2.** The system should be under maintenance every Tuesday between 2.00 am and 2.15 am regularly.
- **2.2.3.** If there exists an ongoing maintenance, the system should inform users about the estimated termination of the construction at least one day before maintenance.
### 2.3. Reliability
- **2.3.1.** The system should generate a proper log file which includes server reports, error logs and user activities when an error occurs.
- **2.3.2.** The system should create backup file everyday.
### 2.4. Security
- **2.4.1.** The system should remind users to change their password after using it 1 year.
- **2.4.2.** The system should require passwords to contain number of characters between 8 and 20; must contain at least one lowercase letter, one uppercase letter, one numeric digit, but cannot contain whitespace.
- **2.4.3.** The system should not allow user to login for 10 minutes after 5 unsuccessful login attempts.
- **2.4.4.** The system should session expiration if a user is inactive for 5 minutes.
- **2.4.5.** The system should have human verification tool (reCAPTCHA) to prevent bots.
### 2.5. Privacy
- **2.5.1.** The system shall secure the private data of users according to [information privacy law](https://www.mevzuat.gov.tr/MevzuatMetin/1.5.6698.pdf).
### 2.6. Database
- **2.6.1.** The system shall encrypt personal data of users with RSA before storing them in the database.
- **2.6.2.** The database architecture should have trigger functionality in the case of unexpected network issues in the middle of value exchanges between users.
- **2.6.3.** The database architecture should handle 97% of the queries less than in 0.1 second.