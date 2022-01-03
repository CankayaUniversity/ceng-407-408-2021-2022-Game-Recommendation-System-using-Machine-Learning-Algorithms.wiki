# 1.INTRODUCTION
## 1.1 Purpose 
The purpose of this project is to design a recommender system that recommends video games to help users to see more similar games to their taste. After the user registers, the system shows the user a few game types and lists the games they may like according to the user's preferences. The user rates the games they played and liked before. In this way, the system can find games that are closest to the user's style. Our main purpose in this document is to explain the requirements and functions of our project. This system is going to be designed as a mobile application. Our mobile application is called ‘RecoSystem’. Our goal is to find users that have drowned to find games. This topic is not just related to game industries, it is a general problem of many industries such as, movies, music, videos, etc.. The system will have core statistics about users and start recommending games. Each user will have a profile of their own where they can rate the recommended games, add a profile picture, and comment on recommended games.

## 1.2 Scope of the Project
The purpose of this project is to suggest games using certain algorithms based on games that people play and like. This system aims to help improve user interactions with the similar games that they have played before. With this system, the time it takes to get personalized advice will be reduced. With this system we aim to bring the feature to the Android platform in which users can access the application more easily. The project will contain specific Machine Learning algorithms to match the users history of played games. 
	First of all, the system will ask the user to choose game genres the user likes. Then, the system will start suggesting games using machine learning algorithms based on the data, which is based on the preferences of other users, and is similar from the database that we will create for the application to the information with the current user. In addition, users can rate the games the user has played and liked before, so the system will be able to make better suggestions. The application will be released to Android platforms, then other platforms in future versions.

## 1.3 Glossary

| Term 				| Definition |
| --- | --- |
| App 				| Application |
| User				| The person using and interacting with the system. | 
| AI				| Artificial Intelligence | 
| ML				| Machine Learning |
| Android			| Android is a mobile operating system which is based on a derived Linux kernel. [16] | 
| Python 			| Python is an interpreted high-level general-purpose programming language.[17]
| Firebase Database		| The Firebase Realtime Database is a cloud-hosted NoSQL database that lets you store and sync data between your users in real time.| 
| React Native			| React Native is an open-source UI software framework created by Meta Platforms, Inc.[18] |
| GUI				| Graphical User Interface | 
| API				| API is an interface that utilizes communication between two clients			[19] | 

## 1.4 Overview of the Document
This document is prepared in accordance with the IEEE Std 1016-2009 [5], IEEE Recommended Practice for Software Requirements Specifications [6]. This document has three main headings. The first main topic is Introduction. The introduction simply explains the main purpose of this project in general. The second main title is the Overall Description. This section considers the determining factors that influence requirements. The third part is Requirements Specification, it contains all the requirements of the system, design constraints etc.


# 2. OVERALL DESCRIPTION

## 2.1 Product Perspective

RecoSystem is developed with machine learning algorithms to recommend games which will be implemented using Python. It will be designed as a mobile application. The development of the RecoSystem application will be implemented with React Native. For the database Firebase Database will be used.
	
* Users register to RecoSystem.
* User will choose tags that they like to play.
* RecoSystem will ask users to rate the games on a scale of 1-5 to see if they like the games. 5 means a like, 1 means a dislike at all.
* RecoSystem will check its data about the games user rates, obtain its tags, checks related games accordingly and, based on the algorithm gets the best results.
* RecoSystem will use the Python Pandas Data Analysis Library to check its datasets, and display recommendation algorithm results. 
* RecoSystem redirects the user to the recommendation page which is the outcome of the algorithm.
* RecoSystem will also use Popularity-Based Recommendation Systems to show users the TOP10 most liked games to help users what the community is rating best.
* RecoSystem shows the user all the games the user can like, decreasing accordingly. Also shows users the Top 10 games most liked.
* Users can rate the games on this page and specify more.
* If the user views their profile they can see the games that's rated in the past, and the user can change ratings as they like.





## 2.2 User Characteristic
### 2.2.1 User
* Users must be familiar with mobile phones.
* Users will have to use an Android phone and download the application in order to access the system.
* Users must have an internet connection.
* When users register, they can choose the genres they like from the game types on the screen.
* Users can rate the recommended games.
* Users can navigate through sections like homepage, profile, game profile.

### 2.2.2 Admin 
* Admins must be familiar with the interface.
* Admin can add newly released games.
* Admin can remove/hide offensive comments.

### 2.2.3 System
* System provides model with algorithm.
* System checks clock.


## 2.3 General Constraints and Assumptions
RecoSystem will be available to everyone with a mobile phone and an internet connection.
The system will be released for android phones. Users must have an android phone.
It will be assumed that users will have an internet connection. Internet connection is a restriction for the system. 
	
# 3. REQUIREMENTS SPECIFICATION 
## 3.1 External Interface Requirements 
### 3.1.1. User Interfaces
The user interface of our application will be in English. However, in later versions there will be multiple language selection options. The system will be quite understandable and easy to use. RecoSystem will be necessary for users to register and login to the application. There will be a home screen, recommendation page, a profile section for users and a game profile section. 

### 3.1.2. Hardware Interfaces 
Mobile phones support 5.1 lollipop and higher and IOS version is to be decided.

### 3.1.3. Software Interfaces
The application will run on Android, Python ML libraries will be used.
### 3.1.4. Communications Interfaces
The user must have an internet connection and an android phone.




## 3.2 Functional Requirements

![Use Case Diagram](https://cdn.discordapp.com/attachments/895701374162051086/918588513857966091/unknown.png)

<br>

|  | |
| --- | --- | 
| Use Case Number | 1 |
| Use case Name|  Delete Games |
| Summary | Delete games from application |
| Actor | Admin |
| Trigger |  Admin clicks on Delete Game button |
| Precondition | User must be an admin. <br> Admin must have access to the internet. <br> Admin must view the game profile. <br> Admin must click on the Delete Game button. <br> Admin must type “I AM SURE” to ensure it is not a misclick. | 
| Scenario | Admin searches for the game that will be removed from the search box. <br> Admin selects the game and views the game profile. <br> At the bottom of the page there is a delete game button only available for admins. <br> Admin clicks on the delete game button. <br> Admin types “I AM SURE” via mobile phones keyboard. |
| Exceptional Situations & Alternative Flow |  Lost connection to the internet. |
| Postcondition: | Actors can no longer view the game. <br> Actors cannot access the game via the search box. <br> Actors can no longer rate the game. |

<br>

|  | |
| --- | --- | 
| Use Case Number | 2 |
| Use case Name | Add New Games |
| Summary | Add new game to application |
| Actor | Admin |
| Trigger | Admin clicks on Add New Game button |
| Precondition | User must be an admin. <br> Admin must have access to the internet. <br> Admin must click on the Add New Game button. <br> Admin must type the name of the new game. <br> Admin must type a description of the new game. <br> Admin must choose a tag for the game from the dropdown list. <br> Admin must click on the confirm button. |
| Scenario: | Admin clicks on the 3 lines at the top left corner of the homepage. <br> Admin enters the new games name. <br> Admin enters new games description <br> Admin can upload an image via mobile phone(not mandatory but advised). <br> Admin clicks on the confirm button. |
| Exceptional Situations & Alternative Flow | Lost connection to the internet. |
| Postcondition | Actors can view and rate the game. <br> Actors can access the game via the search box. |

<br>

| | |
| -- | -- |
| Use Case Number | 3 |
| Use case Name | Edit Game Profile |
| Summary | Edit the existing games profile |
| Actor | Admin |
| Trigger | Admin clicks on Edit Profile Button|
| Precondition | User must be an admin. <br> Admin must have access to the internet. <br> Admin must view the game profile. <br> Admin clicks on Edit profile button <br> Admin can change the game name. <br> Admin can change the game description. <br> Admin can change the tag of the game.|
| Scenario | Admin searches for the game that will be edited from the search box. <br> Admin selects the game and views the game profile. <br> Admin clicks on the edit profile button. <br> Admin fills the “Name” and “Description” in text format. <br> Admin selects a new tag from the dropdown list. |
| Exceptional Situations & Alternative Flow | Lost connection to the internet. <br> Lack of the new tag in the system. |
| Postcondition |  Actors recommendations will be changed.<br> Updated tag will be displayed on the game's profile. |

<br>

| | |
| -- | -- |
| Use Case Number | 4 |
| Use case Name |  Edit Profile |
| Summary | Edit users profile |
| Actor | User, Admin |
| Trigger |  Actor clicks on Edit Profile Button |
| Precondition | Actors must have access to the internet. <br> Actor must view his/her profile. <br> Actor clicks Edit profile button  <br> Actors can upload a new profile picture. <br> Actors can type a new description for their profile. <br> Actor clicks on the save changes button.
| Scenario | Actor clicks on the 3 lines from the top left corner. <br> Actor clicks the view profile button. <br> Actor clicks on the edit profile button. <br> Actors can upload a new profile picture. <br> Actors can type a new description for their profile. <br> Actor clicks on the save changes button.
| Exceptional Situations & Alternative Flow | Lost connection to the internet. |
| Postcondition | Actors' updated profiles will be displayed |

<br>

| | |
| -- | -- |
| Use Case Number | 5 |
| Use Case Name | Login |
| Summary | User logs in the system.|
| Actor | Admin, User |
| Trigger | Login button clicked. |
| Precondition | Actors must be connected to the internet. <br> Actors must have an android phone.<br> Actors must download the application. <br> Actors must be registered.
| Scenario | User enters already existing username and password. <br> Click Login button.|       
| Exceptional Situations & Alternative Flow | The actor’s phone may not be connected to the Internet. <br> Server could be under maintenance. <br> The actor entered an incorrect username or password. <br> There is no account with the entered username. |                                
| Postcondition | If it is the first login of the actor, it is directed to the first time login screen. <br> If it's not the actor's first login, redirects to the home page. |

<br>

| | |
| -- | -- |
| Use Case Number | 6 |
| Use Case Name | Register |
| Summary | Actor registers to the system |
| Actor | Admin, User |
| Trigger | Register button clicked |
| Precondition | Actors must be connected to the internet. <br> Actors must have an android phone. <br> Actors must download the application. |
| Scenario | Actors must enter information such as username, age, gender, email, password, and location. <br> The actor must re-enter the password for verification purposes. <br> Email verification link will be sent to the actor. <br> Actor registers to the system after clicking on the link. |
| Exceptional Situations & Alternative Flow | The actor's phone may not be connected to the Internet. <br> Server could be under maintenance. <br> The email or username entered by the user has been used before. |
| Postcondition | Actors redirect to the login page. |

<br>

| | |
| -- | -- |
| Use Case Number | 7 |
| Use Case Name | Choose Liked Games |
| Summary | Actors choose the games they have played and liked at the first login after registration |
| Actor |  Admin, User |
| Trigger | After first time login |
| Precondition | Actors must be connected to the internet. <br> Actors must have an android phone. <br> Actors must download the application. <br> Actors must be registered.
<br> Actors must login to the system for the first time. |
| Scenario | The first time screen appears when the actor logs into the system for the first time. <br> Actor sees the names and pictures of many games on the screen. <br> Actor chooses the games he has played before and likes. <br> Clicks the Next button. |
| Exceptional Situations & Alternative Flow | The actor’s phone may not be connected to the Internet. <br> Actor must check the internet connection. <br> Server could be under maintenance. <br> Actor must restart the application. |
| Postcondition | Actors redirect to the select tag page. |


<br>

| | |
| -- | -- |
| Use Case Number | 8 |
| Use Case Name | Edit Liked Games |
| Summary | Edit the existing liked games |
| Actor | User, Admin |
| Trigger | Actors click on the Change Liked Games button on their profile |
| Precondition | Actors already liked some games on their first login |
| Scenario | Actors enter their profile. <br> Actors click on Change Liked Games. <br> Actors choose or discard their liked games. <br> They click Save and redirect to their profile page. |
| Exceptional Situations & Alternative Flow | - |	
| Postcondition | Actors change their liked games. |

<br>

| | |
| -- | -- |
| Use Case Number | 9 |
| Use Case Name | Search for Games |
| Summary | Actors write the keywords for the game they are looking for. |
| Actor | User, Admin |
| Trigger | Actors click on search bar. |
| Precondition | Any keyword must be entered before pressing Search button. |
| Scenario | Actors get into the home page. <br> Actors click on the search bar and write keywords for the game they are looking for and click the Search button. <br> Any games matched with keywords are shown. |
| Exceptional Situations & Alternative Flow | If there is nothing entered, and clicked search, nothing happens. |
| Postcondition | System finds and shows Actors the games they searched. |

<br>

| | |
| -- | -- |
| Use Case Number | 10 |
| Use Case Name | Rate the Games |
| Summary | Actors rate the games scaling from 1-5. |
| Actor | User, Admin |
| Trigger | Actors click on stars on the game’s profile. |
| Precondition | - |
| Scenario | Actors find the game they want to rate. <br> Actors click on the game and enter the game’s profile. <br> Actors choose how many stars they want to give to the game ranging from 1 to 5. <br> Actors click on the star they want to give. |
| Exceptional Situations & Alternative Flow | If actors are already rated but want to change the rating, they can click on stars again with a different star chosen. |
| Postcondition | Rating to a game has given ranging from 1 to 5 by Actors. |

<br>

| | |
| -- | -- |
| Use Case Number | 11 |
| Use Case Name | Select Tags |
| Summary | Users select the tags of games that they like. |
| Actor | User, Admin |
| Trigger | After the first time login and choosing liked games, actor redirects to this page after clicking Next. |
| Precondition | - |
| Scenario | After Actors login for the first time and choose liked games, Actors redirect to this page. <br> Actors can see and search any game on this page and choose the tags that they like. <br> Actors click on the Done button and redirects to the home page. |
| Exceptional Situations & Alternative Flow | - |
| Postcondition | Actors can see related games  on home screen according to what they selected from |

<br>

| | |
| -- | -- |
| Use Case Number | 12 |
| Use Case Name | Edit Liked Tags |
| Summary | Actors change what they liked before |
| Actor | User, Admin |
| Trigger | Actors click on the Change Liked Tags button on their profile |
| Precondition | Actors already liked some tags on their first login |
| Scenario | Actors enter their profile. <br> Actors click on Change Liked Tags <br> Actors choose or discard their liked tags. <br> They click Save and redirect to their profile page. |
| Exceptional Situations & Alternative Flow | - |
| Postcondition | Actors change their liked tags. |

<br>

| | |
| -- | -- |
| Use Case Number | 13 |
| Use Case Name | Comment on Games |
| Summary | Actors can write comments on games |
| Actor | User, Admin |
| Trigger | Actors click on comment section |
| Precondition | - |
| Scenario | Actors click on the game they want to comment. <br> Actors write on the section below the game profile. <br> Actors click Send button to send the comment they wrote. |
| Exceptional Situations & Alternative Flow | - |
| Postcondition | Comment is shown on the game profile. |

<br>

| | |
| -- | -- |
| Use Case Number | 14 |
| Use Case Name | Check Recommended Games |
| Summary | Actors check the recommendation page to see recommended games. |
| Actor | User, Admin |
| Trigger | Actors click on the Recommended Games page. |
| Precondition | Actors chose tags and liked games when they first login. |
| Scenario | Actors click on the Recommended Games page button from the home page. <br> Actors can see recommended games that algorithm has provided. |
| Exceptional Stiuations & Alternative Flow | - |
| Postcondition | Actors can see recommended games. |

<br>

| | |
| -- | -- |
| Use Case Number | 15 |
| Use Case Name | Create Model |
| Summary | System recommendation algorithm creates model |
| Actor | User, Admin, System |
| Trigger | After Actors’s first time login process ends. |
| Precondition | First time login. |
| Scenario | Actors first time log in. <br> After Actors chose tags and liked games, algorithm creates model. |
| Exceptional Stiuations & Alternative Flow | If no user or admin has logged in yet, <br> Algorithm uses raw dataset to create model. |
| Postcondition | Model created for recommending games. |

<br>

| | |
| -- | -- |
| Use Case Number | 16 |
| Use Case Name | Update Model |
| Summary | Every 24 hours System updates model. |
| Actor | System |
| Trigger | Every 24 hours at 12am |
| Precondition |  A model has been created before. |
| Scenario | System checks if the clock is 12am. <br> System considers last 24 hours datas to update the model. |
| Exceptional Stiuations & Alternative Flow | Even though no new data processed last 24  |
| Postcondition | New model created based on the old model. |

<br>

| | |
| -- | -- |
| Use Case Number | 17 |
| Use Case Name | Get Recommendations |
| Summary | User views the recommendations. |
| Actor | Admin, User |
| Trigger | View Recommendation Page |
| Precondition | Actor clicks the recommendation page by button of the home page. |
| Scenario | Actor logs in to the system. <br> Actor clicks on the recommendation page from the button of the home page. |
| Exceptional Stiuations & Alternative Flow | - |
| Postcondition | Actor can view recommended games |

<br>


## 3.3 Software System attributes 
### 3.3.1. Portability 
RecoSystem is designed for the devices Android version 5.1(Lollipop) and above, so RecoSystem can work for new versions of the Android platform. With the upcoming updates, we are going to release IOS versions.
	
### 3.3.2. Usability 
* Software should be able to let users see images clearly.
* Software should be able to let users rate
### 3.3.3. Adaptability 
There are 2 user types, both can use the application differently.
## 3.4 Safety Requirement 
For security reasons, users can not access the database or add new games to the app.The users must choose at least 8 characters long, must include alphanumeric and special characters 









# 4. References


[1] Wikipedia: Android (operating system),(2021, Dec 6). https://en.wikipedia.org/wiki/Android_(operating_system) <br>
[2] Wikipedia: Python (programming language),(2021, Dec 7). https://en.wikipedia.org/wiki/Python_(programming_language) <br>
[3] Wikipedia: React Native,(2021, Nov 15). https://en.wikipedia.org/wiki/React_Native <br>
[4] MuleSoft: What is an API? (Application Programming Interface) (2021). https://www.mulesoft.com/resources/api/what-is-an-api	 <br>
[5] "IEEE 1016-2009 - IEEE Standard for Information Technology--Systems Design--Software Design Descriptions", Standards.ieee.org, 2020. [Online]. Available: https://standards.ieee.org/standard/1016-2009.html. [Accessed: 08- Dec- 2021]. <br>
[6] "IEEE 830-1998 - IEEE Recommended Practice for Software Requirements Specifications", Standards.ieee.org, 2020. [Online]. Available: https://standards.ieee.org/standard/830-1998.html. [Accessed: 08- Dec- 2021].