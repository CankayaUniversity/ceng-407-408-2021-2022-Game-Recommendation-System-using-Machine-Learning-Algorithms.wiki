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
|REC.BTN.01	|3.2.17	|H	|Select 'Get Recommendation' button and there will open this page.

## 6.5 Rate the Games (RATE.GMS)
|TC ID | Requirements | Priority | Scenario|
| -- | -- | -- | -- |
|RATE.GMS.01	|3.2.10	|H	|Rate the games.
|RATE.GMS.02	|3.2.10	|H	|Leave the rating area empty.

## 6.6 Profile Button (PRFL.BTN)
|TC ID | Requirements | Priority | Scenario|
| -- | -- | -- | -- |
|PRFL.BTN.01	|3.2.4	|M	|Select 'Profile' button and there will open this page.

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

| | |
| -- | -- |
|TC ID | REG.BTN.01|
|Purpose |'Register' button and there will open register page 
| Requirements |3.2.6 |
 | Priority |High  |
| Estimated Time Needed |Less than 1 minute  |
| Dependency | Register page should be displayed|  
| Setup |Register page should be accessible.|  
|  Procedure |Click on the Register Page.  
| Cleanup|Logout |

<br> <br>
| | |
| -- | -- |
|TC ID | REG.BTN.02|
|Purpose	|Enter non-existing username and non-existing email with valid password.
|Requirements	|3.2.6
|Priority	|High
|Estimated Time Needed	|Less than 1 minute
|Dependency	|Register page should be displayed
|Setup	|Register page should be accessible.
|Procedure	|Click on the Register Page. <br> Enter a non-existing username <br> Enter a non-existing email  <br> Enter a valid password <br> Press Register button. 
|Cleanup	|Refresh|

<br> <br>
| | |
| -- | -- |
|TC ID | REG.BTN.03|
|Purpose	|Enter non-existing username and non-existing email with invalid password.
|Requirements	|3.2.6
|Priority	|High
|Estimated Time Needed	|Less than 1 minute
|Dependency	|Register page should be displayed
|Setup	|Register page should be accessible.
|Procedure	|Click on the Register Page. <br> Enter a non-existing username <br> Enter a non-existing email  <br> Enter a invalid password <br> Press Register button. 
|Cleanup	|Refresh|

<br> <br>
| | |
| -- | -- |
|TC ID | REG.BTN.04|
|Purpose	|Enter existing username and non-existing email with valid password.
|Requirements	|3.2.6
|Priority	|High
|Estimated Time Needed	|Less than 1 minute
|Dependency	|Register page should be displayed
|Setup	|Register page should be accessible.
|Procedure	|Click on the Register Page. <br> Enter an existing username <br> Enter a non-existing email  <br> Enter a valid password <br> Press Register button. 
|Cleanup	|Refresh|

<br> <br>
| | |
| -- | -- |
|TC ID | REG.BTN.05|
|Purpose	|Enter existing username and non-existing email with invalid password.
|Requirements	|3.2.6
|Priority	|High
|Estimated Time Needed	|Less than 1 minute
|Dependency	|Register page should be displayed
|Setup	|Register page should be accessible.
|Procedure	|Click on the Register Page. <br> Enter an existing username <br> Enter a non-existing email  <br> Enter a invalid password <br> Press Register button. 
|Cleanup	|Refresh|


<br> <br>
| | |
| -- | -- |
|TC ID | REG.BTN.06|
|Purpose	|Enter non-existing username and existing email with valid password.
|Requirements	|3.2.6
|Priority	|High
|Estimated Time Needed	|Less than 1 minute
|Dependency	|Register page should be displayed
|Setup	|Register page should be accessible.
|Procedure	|Click on the Register Page. <br> Enter a non-existing username <br> Enter a existing email  <br>Enter a valid password <br> Press Register button. 
|Cleanup	|Refresh|

<br> <br>
| | |
| -- | -- |
|TC ID | REG.BTN.07|
|Purpose	|Enter non-existing username and existing email with invalid password.
|Requirements	|3.2.6
|Priority	|High
|Estimated Time Needed	|Less than 1 minute
|Dependency	|Register page should be displayed
|Setup	|Register page should be accessible.
|Procedure	|Click on the Register Page. <br> Enter a non-existing username <br> Enter a existing email  <br>Enter a invalid password <br> Press Register button. 
|Cleanup	|Refresh|

<br> <br>
| | |
| -- | -- |
|TC ID | REG.BTN.08|
|Purpose	|Enter existing username and existing email with valid password.
|Requirements	|3.2.6
|Priority	|High
|Estimated Time Needed	|Less than 1 minute
|Dependency	|Register page should be displayed
|Setup	|Register page should be accessible.
|Procedure	|Click on the Register Page. <br> Enter an existing username <br> Enter a existing email <br> Enter a valid password <br> Press Register button. 
|Cleanup	|Refresh|

<br> <br>
| | |
| -- | -- |
|TC ID | REG.BTN.09|
|Purpose	|Enter existing username and existing email with invalid password.
|Requirements	|3.2.6
|Priority	|High
|Estimated Time Needed	|Less than 1 minute
|Dependency	|Register page should be displayed
|Setup	|Register page should be accessible.
|Procedure	|Click on the Register Page. <br> Enter an existing username <br> Enter a existing email <br> Enter a invalid password <br> Press Register button. 
|Cleanup	|Refresh|

<br> <br>
| | |
| -- | -- |
|TC ID | REG.BTN.10|
|Purpose	|Leave the username or email or password fields blank.
|Requirements	|3.2.6
|Priority	|High
|Estimated Time Needed	|Less than 1 minute
|Dependency	|Register page should be displayed
|Setup	|Register page should be accessible.
|Procedure	|Click on the Register Page. <br> Leave the blank all the fields <br> Press Register button. 
|Cleanup	|Refresh|

<br> <br>
| | |
| -- | -- |
|TC ID | LOG.BTN.01|
|Purpose	|Select ‘Login’ button and there will open login page.
|Requirements	|3.2.5
|Priority	|High
|Estimated Time Needed	|Less than 1 minute
|Dependency	|Login page should be displayed.
|Setup	|Login page should be accessible.
|Procedure	|Click on the Login Page.  
|Cleanup	|Logout |

<br> <br>
| | |
| -- | -- |
|TC ID | LOG.BTN.02|
|Purpose	|Enter existing username with invalid password.
|Requirements	|3.2.5
|Priority	|High
|Estimated Time Needed	|Less than 1 minute
|Dependency	|Login page should be displayed.
|Setup	|Login page should be accessible.
|Procedure	|Click on the Login Page. <br> Enter an existing username <br> Enter a invalid password <br> Press Login button. 
|Cleanup	|Refresh|

<br> <br>
| | |
| -- | -- |
|TC ID | LOG.BTN.03|
|Purpose	|Enter non-existing username with invalid password.
|Requirements	|3.2.5
|Priority	|High
|Estimated Time Needed	|Less than 1 minute
|Dependency	|Login page should be displayed.
|Setup	|Login page should be accessible.
|Procedure	|Click on the Login Page. <br> Enter a non-existing username <br> Enter a invalid password <br> Press Login button. 
|Cleanup	|Refresh|

<br> <br>
| | |
| -- | -- |
|TC ID | LOG.BTN.04|
|Purpose	|Enter existing username with valid password.
|Requirements	|3.2.5
|Priority	|High
|Estimated Time Needed	|Less than 1 minute
|Dependency	|Login page should be displayed.
|Setup	|Login page should be accessible.
|Procedure	|Click on the Login Page. <br> Enter an existing username <br> Enter a valid password <br> Press Login button. 
|Cleanup	|Refresh|

<br> <br>
| | |
| -- | -- |
|TC ID | LOG.BTN.05|
|Purpose	|Enter non-existing username with valid password.
|Requirements	|3.2.5
|Priority	|High
|Estimated Time Needed	|Less than 1 minute
|Dependency	|Login page should be displayed.
|Setup	|Login page should be accessible.
|Procedure	|Click on the Login Page. <br> Enter a non-existing username <br> Enter a valid password <br> Press Login button. 
|Cleanup	|Refresh|

<br> <br>
| | |
| -- | -- |
|TC ID | SRCH.BTN.01|
|Purpose	|Search for existing game name.
|Requirements	|3.2.9
|Priority	|Medium
|Estimated Time Needed	|Less than 1 minute
|Dependency	|Search button should be displayed.
|Setup	|Search button should be accessible.
|Procedure	|Click on the Search Button. <br> Enter an existing game name<br>  Press Search button. 
|Cleanup	|Logout|

<br> <br>
| | |
| -- | -- |
|TC ID | SRCH.BTN.02|
|Purpose	|Search for non-existing game name.
|Requirements	|3.2.9
|Priority	|Medium
|Estimated Time Needed	|Less than 1 minute
|Dependency	|Search button should be displayed.
|Setup	|Search button should be accessible.
|Procedure	|Click on the Search Button. <br> Enter a non-existing game name<br>  Press Search button. 
|Cleanup	|Logout|

<br> <br>
| | |
| -- | -- |
|TC ID | SRCH.BTN.02|
|Purpose	|Search for existing game tag.
|Requirements	|3.2.9
|Priority	|Medium
|Estimated Time Needed	|Less than 1 minute
|Dependency	|Search button should be displayed.
|Setup	|Search button should be accessible.
|Procedure	|Click on the Search Button. <br> Enter an existing game tag<br>  Press Search button. 
|Cleanup	|Logout|

<br> <br>
| | |
| -- | -- |
|TC ID | SRCH.BTN.02|
|Purpose	|Search for non-existing game tag.
|Requirements	|3.2.9
|Priority	|Medium
|Estimated Time Needed	|Less than 1 minute
|Dependency	|Search button should be displayed.
|Setup	|Search button should be accessible.
|Procedure	|Click on the Search Button. <br> Enter a non-existing game tag<br>  Press Search button. 
|Cleanup	|Logout|

<br> <br>
| | |
| -- | -- |
|TC ID | REC.BTN.01|
|Purpose	|Select 'Get Recommendation' button and there will open this page.
|Requirements	|3.2.17
|Priority	|High
|Estimated Time Needed	|Less than 1 minute
|Dependency	|Get Recommendation button should be displayed.
|Setup	|Get Recommendation button should be accessible.
|Procedure	|Click on the Get Recommendation Button. 
|Cleanup	|Logout|

<br> <br>
| | |
| -- | -- |
|TC ID | RATE.GMS.01|
|Purpose	|Rate the games.
|Requirements	|3.2.10
|Priority	|High
|Estimated Time Needed	|Less than 1 minute
|Dependency	|Rate Games button should be displayed.
|Setup	|Rate Games button should be accessible.
|Procedure	|Click on the Rate Games. <br> Rate the games. <br> Click save button.
|Cleanup	|Logout|

<br> <br>
| | |
| -- | -- |
|TC ID | RATE.GMS.02|
|Purpose	|Leave the rating area empty.
|Requirements	|3.2.10
|Priority	|High
|Estimated Time Needed	|Less than 1 minute
|Dependency	|Rate Games button should be displayed.
|Setup	|Rate Games button should be accessible.
|Procedure	|Click on the Rate Games. <br> Leave the rate area empty. <br> Click save button.
|Cleanup	|Logout|

<br> <br>
| | |
| -- | -- |
|TC ID | PRFL.BTN.01|
|Purpose	|Select 'Profile' button and there will open this page
|Requirements	|3.2.4
|Priority	|Medium
|Estimated Time Needed	|Less than 1 minute
|Dependency	|Profile button should be displayed.
|Setup	|Profile  button should be accessible.
|Procedure	|Click on the Profile button. 
|Cleanup	|Logout|

<br> <br>
| | |
| -- | -- |
|TC ID | DLT.GMS.01|
|Purpose	|Delete existing games.
|Requirements	|3.2.1
|Priority	|High
|Estimated Time Needed	|Less than 1 minute
|Dependency	|Delete button should be displayed.
|Setup	|Delete button should be accessible.
|Procedure	|Click on the game profile <br> Click on the Delete button. 
|Cleanup	|Refresh|

<br> <br>
| | |
| -- | -- |
|TC ID | ADD.GMS.01|
|Purpose	|Delete existing games.
|Requirements	|3.2.2
|Priority	|High
|Estimated Time Needed	|Less than 1 minute
|Dependency	|Add button should be displayed.
|Setup	|Add button should be accessible.
|Procedure	|Click on the Add games button. <br> Add game's information. 
|Cleanup	|Refresh|

<br> <br>
| | |
| -- | -- |
|TC ID | EDIT.GMS.01|
|Purpose	|Select ‘Edit Liked Games’ button and there will open this page.
|Requirements	|3.2.8
|Priority	|Medium
|Estimated Time Needed	|Less than 1 minute
|Dependency	|Edit Liked Games button should be displayed.
|Setup	|Edit Liked Games button should be accessible.
|Procedure	|Click on the Edit Liked Games button.
|Cleanup	|Refresh|

<br> <br>
| | |
| -- | -- |
|TC ID | EDIT.GMS.02|
|Purpose	|Change the liked games.
|Requirements	|3.2.8
|Priority	|Medium
|Estimated Time Needed	|Less than 1 minute
|Dependency	|Edit Liked Games button should be displayed.
|Setup	|Edit Liked Games button should be accessible.
|Procedure	|Click on the Edit Liked Games button. <br> Change the liked games. <br> Save changes. 
|Cleanup	|Refresh|

<br> <br>
| | |
| -- | -- |
|TC ID | EDIT.TAGS.01|
|Purpose	|Select ‘Edit Liked Tags’ button and there will open this page.
|Requirements	|3.2.12
|Priority	|Medium
|Estimated Time Needed	|Less than 1 minute
|Dependency	|Edit Liked Tags button should be displayed.
|Setup	|Edit Liked Tags button should be accessible.
|Procedure	|Click on the Edit Liked Tags button.
|Cleanup	|Refresh|

<br> <br>
| | |
| -- | -- |
|TC ID | EDIT.TAGS.02|
|Purpose	|Change the liked tags.
|Requirements	|3.2.12
|Priority	|Medium
|Estimated Time Needed	|Less than 1 minute
|Dependency	|Edit Liked Tags button should be displayed.
|Setup	|Edit Liked Tags button should be accessible.
|Procedure	|Click on the Edit Liked Tags button. <br> Change the liked Tags. <br> Save changes. 
|Cleanup	|Refresh|


# 8. Test Results
Test implementations are not yet complete.



