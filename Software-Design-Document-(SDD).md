# 1. Introduction
## 1.1 Purpose
The purpose of this project is to design a recommender system that recommends video games. Building a system that suggests video games to any user with any taste is the main purpose. This documentation includes detailed information about the design of the project.
## 1.2 Scope of Project
The project aims to recommend video games using user data and applying certain algorithms. This document will show how system functions, data transferred and give details of implementation. 
## 1.3 Glossary
| Term 				| Definition |
| --- | --- |
| App 				| Application |
| User				| The person using and interacting with the system. | 
| ML				| Machine Learning |
| Android			| Android is a mobile operating system which is based on a derived Linux kernel.  [1] | 
| Python 			| Python is an interpreted high-level general-purpose programming language. [2]
| Firebase Database		| The Firebase Realtime Database is a cloud-hosted NoSQL database that lets you store and sync data between your users in real time.|
| HTML | The HyperText Markup Language (HTML) is the standard markup language for documents designed to be displayed in a web browser. It can be assisted by technologies such as CSS and JavaScript.|
| CSS  |  Cascading Style Sheets (CSS) is a style sheet language used for describing the presentation of a document written in a markup language such as HTML. |
| JavaScript		| JavaScript is a dynamic programming language that is widely used in web browsers. |
| React Native			| React Native is an open-source UI software framework created by Meta Platforms, Inc. [3]|




# 2. ARCHITECTURE DESIGN
## 2.1 Technologies Used
RecoSystem uses many technologies and algorithms and combines all in a way that their best parts are used. RecoSystem uses Python Pandas Data Analysis Library to manage datasets and user data. RecoSystem uses Firebase database to manage databases and users. RecoSystem is developed with React Native and includes HTML, CSS, Javascript. Mobile phones support 5.1 lollipop and higher required.






## 2.2 Use Case Diagram
![Use Case Diagram](https://cdn.discordapp.com/attachments/895701374162051086/918588513857966091/unknown.png)




## 2.3 Activity Diagram
These Diagrams show how the user interacts with the system and the capabilities of Admin.
### 2.3.1 Admin Activity Diagram

![Activity Diagram](https://media.discordapp.net/attachments/895701374162051086/926144963539005540/unknown.png)







### 2.3.2 User Activity Diagram

![Activity Diagram](https://media.discordapp.net/attachments/895701374162051086/926143023140708362/unknown.png?width=608&height=676)
## 2.4 Class Diagram
![Class Diagram](https://cdn.discordapp.com/attachments/895701374162051086/926454323330826250/unknown.png)


## 2.5 Architectural Design
![Architectural Design](https://media.discordapp.net/attachments/895701374162051086/926437163812417566/Untitled_Diagram.png)

Application Server: An application server is used to keep the selections made for the recommendation, to keep the application up-to-date, such as the initial registration information.

Database Server: The data or backend layer of a web application is the database server, which handles system data and transports data to and from the system database.

## 2.6 Sequence Diagram
### 2.6.1 Register and Login Diagram
![RegLogin](https://cdn.discordapp.com/attachments/895701374162051086/927649999578333214/unknown.png)
### 2.6.2 Home Page Diagram
![HomePage](https://cdn.discordapp.com/attachments/895701374162051086/927650046843969536/unknown.png)
### 2.6.3 Game Page Diagram
![ItemPage](https://cdn.discordapp.com/attachments/895701374162051086/927650119938088980/unknown.png)

# 3. User Interface
## 3.1 Register Page
![Register](https://media.discordapp.net/attachments/895701374162051086/925809694415655002/unknown.png?width=482&height=676)





## 3.2 User Tag Settings Page
After registering, this page will appear.<br><br>
![Select Tag ](https://media.discordapp.net/attachments/895701374162051086/925814218517786644/unknown.png)













## 3.3 User Liked Games Page
After registering and choosing your favorite game tags, a page appears where you can rate the games you have played and liked before.
<br><br>
![Liked Games](https://media.discordapp.net/attachments/895701374162051086/925819597427466301/unknown.png?width=543&height=676)









## 3.4 Login Page
![Login](https://media.discordapp.net/attachments/895701374162051086/925806480618324008/unknown.png)




## 3.5 Home Page
After logging in, you will be directed to the homepage. On this page, there are recommendations given by the system based on your previous selections. You can also see the 10 most liked games on this page. <br><br>
![Home Page](https://media.discordapp.net/attachments/895701374162051086/925826035629559880/unknown.png?width=475&height=676)





## 3.6 Profile Page
When you click the profile icon in the upper right, you will come to your profile page. You can see and change the tags you like from the games you have previously rated. <br><br>
![Profile Page](https://media.discordapp.net/attachments/895701374162051086/926128738041749514/unknown.png?width=523&height=676)





## 3.7 Game Profile Page
Each game will have its own page. Information about the game, comments and used rates can be seen here. <br>
![Game Profile Page](https://media.discordapp.net/attachments/895701374162051086/926131164853444658/unknown.png?width=535&height=675)

# 4. References
[1] Wikipedia: Android (operating system),(2021, Dec 6). https://en.wikipedia.org/wiki/Android_(operating_system)<br>
[2] Wikipedia: Python (programming language),(2021, Dec 7). https://en.wikipedia.org/wiki/Python_(programming_language)<br>
[3] Wikipedia: React Native,(2021, Nov 15). https://en.wikipedia.org/wiki/React_Native



