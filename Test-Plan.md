# 1. Introduction
## 1.1 Overview
In this test plan, game recommendation system called RecoSystem will be tested. With this test plan, the functional and performance requirements of the system will be tested. Requirements, functions and more details were previously specified in the SRS and SDD documents.
## 1.2 Scope
This document contains the test plan of the use cases. In this document, we have provided information on how our test criteria will be and how we will apply them.
## 1.3 Terminology
| Term 				| Definition |
| --- | --- |
|RS	|Recommendation System|
|TP	|Test Plan|
|SRS	|Software Requirements Specification|
|SDD	|Software Design Document|

# 2. FEATURES TO BE TESTED
In this section, we will provide general information about the features to be tested. For each feature mentioned here, there will be a Test Design Specification.
## 2.1 Register Button (REG.BTN)
It is used to register so that new users can use the features of the system.
## 2.2 Login Button (LOG.BTN)
It is used for users to log in to the system so that they can use the features of the system.
## 2.3 Search Button (SRCH.BTN)
Users use it to find the game they are looking for.
## 2.4 Get Recommendation Button (REC.BTN)
After users do the necessary steps, they use it to see the games that suit their taste.
## 2.5 Rate the Games (RATE.GMS)
Users can rate their favorite games. This way, the system can offer better recommendations.
## 2.6 Profile Button (PRFL.BTN)
Users enter here to view their profiles.
## 2.7 Delete Games (DLT.GMS)
The admin can delete the game when necessary and use it here.
## 2.8 Add New Games (ADD.GMS)
Admin uses here to add a new game.
## 2.9 Edit Liked Games (EDIT.GMS)
Users can change liked games here.
## 2.10 Edit Liked Tags (EDIT.TAGS)
Users can change liked tags here.

# 3. FEATURES NOT TO BE TESTED
Performance will not be tested. With this test plan, no loading tests will be applied to the system.

# 4. ITEM PASS/FAIL CRITERIA
## 4.1 Exit Criteria
The system will be considered successful when it fulfills the functions we have determined beforehand. These functions are explained in detail in our SRS and SDD documentation.
# 5. REFERENCES
[1] Group5_SRS, April 2, 2022. Available:
https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Game-Recommendation-System-using-Machine-Learning-Algorithms/wiki/Software-Requirements-Specification-(SRS) <br>
[2] Group5_SDD, April 2, 2022. Available: 
https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Game-Recommendation-System-using-Machine-Learning-Algorithms/wiki/Software-Design-Document-(SDD) <br> <br>

# 6. TEST DESIGN SPECIFICATIONS
## 6.1 Register Button (REG.BTN)
|TC ID | Requirements | Priority | Scenario|
| -- | -- | -- | -- |
| REG.BTN.01	| 3.2.6	| H	| Select 'Register' button and there will open register page
| REG.BTN.02	| 3.2.6	| H	| Enter non-existing username and non-existing email with valid password.
| REG.BTN.03	| 3.2.6	| H	| Enter non-existing username and non-existing email with invalid password.
| REG.BTN.04	| 3.2.6	| H	| Enter existing username and non-existing email with valid password.
| REG.BTN.05	| 3.2.6	| H	| Enter existing username and non-existing email with invalid password.
| REG.BTN.06	| 3.2.6	| H	| Enter non-existing username and existing email with valid password.
| REG.BTN.07	| 3.2.6	| H	| Enter non-existing username and existing email with invalid password.
| REG.BTN.08	| 3.2.6	| H 	| Enter existing username and existing email with valid password.
| REG.BTN.09	| 3.2.6	| H	| Enter existing username and existing email with invalid password.
| REG.BTN.10	| 3.2.6	| H	| Leave the username or email or password fields blank.

## 6.2 Login Button (LOG.BTN)
|TC ID | Requirements | Priority | Scenario|
| -- | -- | -- | -- |
|LOG.BTN.01	|3.2.5	|H	|Select ‘Login’ button and there will open login page.
|LOG.BTN.02	|3.2.5	|H	|Enter existing username with invalid password.
|LOG.BTN.03	|3.2.5	|H	|Enter non-existing username with invalid password.
|LOG.BTN.04	|3.2.5	|H	|Enter existing username with valid password.
|LOG.BTN.05	|3.2.5	|H	|Enter non-existing username with valid password.

## 6.3 Search Button (SRCH.BTN)
|TC ID | Requirements | Priority | Scenario|
| -- | -- | -- | -- |
|SRCH.BTN.01	|3.2.9	|M	|Search for existing game name.
|SRCH.BTN.02	|3.2.9	|M	|Search for non-existing game name.
|SRCH.BTN.03	|3.2.9	|M	|Search for existing game tag.
|SRCH.BTN.04	|3.2.9	|M	|Search for non-existing game tag.

## 6.4 Get Recommendation Button (REC.BTN)
|TC ID | Requirements | Priority | Scenario|
| -- | -- | -- | -- |
|REC.BTN.01	|3.2.17	|H	|Select 'Get Recommendation' button and there will open login page.

## 6.5 Rate the Games (RATE.GMS)
|TC ID | Requirements | Priority | Scenario|
| -- | -- | -- | -- |
|RATE.GMS.01	|3.2.10	|H	|Rate the games.
|RATE.GMS.02	|3.2.10	|H	|Leave the rating area empty.

## 6.6 Profile Button (PRFL.BTN)
|TC ID | Requirements | Priority | Scenario|
| -- | -- | -- | -- |
|PRFL.BTN.01	|3.2.4	|M	|Select 'Profile' button and there will open login page.

## 6.7 Delete Games (DLT.GMS)
|TC ID | Requirements | Priority | Scenario|
| -- | -- | -- | -- |
|DLT.GMS.01	|3.2.1	|M	|Delete existing games.


## 6.8 Add New Games (ADD.GMS)
|TC ID | Requirements | Priority | Scenario|
| -- | -- | -- | -- |
|ADD.GMS.01	|3.2.2	|M	|Add non-existing games.

## 6.9 Edit Liked Games (EDIT.GMS)
|TC ID | Requirements | Priority | Scenario|
| -- | -- | -- | -- |
|EDIT.GMS.01	|3.2.8	|M	|Select ‘Edit Liked Games’ button and there will open this page.
|EDIT.GMS.01	|3.2.8	|M	|Change the liked games.

## 6.10 Edit Liked Tags (EDIT.TAGS)
|TC ID | Requirements | Priority | Scenario|
| -- | -- | -- | -- |
|EDIT.TAGS.01	|3.2.12	|M	|Select ‘Edit Liked Tags’ button and there will open this page.
|EDIT.TAGS.01	|3.2.12	|M	|Change the liked tags.

# 7. Detailed Test Cases
# 8. Test Results
Test implementations are not yet complete.



