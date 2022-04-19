# Introduction: 
This is a React Native Application for students to upload used textbooks for sale and arrange for in-person sale of the textbooks. 
Screenshots of the app in use are provided below: 
![image](https://user-images.githubusercontent.com/39814909/163694628-79128658-0191-49bf-a612-5435c5a4dfeb.png)
![image](https://user-images.githubusercontent.com/39814909/163694632-c93d4c5a-543f-4fc9-8f9d-fea9b295a3ad.png)

# Selected issues: 
 - describe the selected feature(s) and/or bug(s) and the main group member who is responsible for each one (or state if there is joint responsibility)
## 1. Add Feature: Warning to make an account before uploading a listing
- Group Member: Russell Waterhouse
- Description: A user that is not logged in cannot create a listing on this app. However, a user that is not logged in can attempt to create a listing with no warning that this is a requirement.   
The feature is to check if the user is logged in BEFORE they try to create a listing. 
If the user is not logged in, a red banner should display at the top of the screen with the following text:  
"WARNING: YOU ARE NOT LOGGED IN. YOU MUST BE LOGGED IN TO CREATE A LISTING"  

## 2. Fix Bug: Recent Chat information returning NULL
- Group Member: Nicole Makarowski
- Description: Chat page should include list of chats with last sent message and the time the message was sent. The object that retrieved this information would return as NULL and lead to the page attempting to render a NULL object, and the page would crash. To address this, the recent object that holds this information will be initialized as empty strings and implement error catching to address errors when retrieving objects.
![image](https://user-images.githubusercontent.com/37052386/163896552-9178c101-bc88-4fec-8fcb-31f65ca945fa.png)


## 3. TODO: 
- Group Member: 
- Description: 
# Implementation: 
- describe how you implemented the feature or fixed the bug
## 1. "Not Logged In" Warning Implementation Details: 
This feature was somewhat simple to add, in large part thanks to the good design of the application. 
First, in the View, we add a placeholder for the warning message that is initialized to the empty string:
![image](https://user-images.githubusercontent.com/39814909/163694426-782349ae-bab8-46c6-aef3-77e6c102c70a.png)
![image](https://user-images.githubusercontent.com/39814909/163694433-ab40acb7-cb7d-4255-a8a6-f7c9e12611ec.png)
  
Then we add in the business logic to update the string to the error message when the call to find the logged in user's username fails: 
![image](https://user-images.githubusercontent.com/39814909/163694460-c7c3f993-d20c-4312-9f37-fda9d3069789.png)

With these two hooked together, we have a complete solution.   
When the page loads the app checks whether the user is logged in.  
If the user is logged in, the warning message remains an empty string, and no warning is displayed to the user.   
If the user is NOT logged in, the warning message updates to the red banner alerting the user that they need to log in. 


## 2. Null Check on Chat Objects
## 3. 
# Test: Describe how you tested the feature/bug. 
- (Include test protocol and / or screen shots)
## 1. "Not Logged In" Warning Tests
This feature, because it is largely UI-based, was tested with [Cypress Functional Tests](https://www.cypress.io/). A screenshot of the test is provided below. 
![image](https://user-images.githubusercontent.com/39814909/163694012-338428a2-23dc-4083-9587-28f6ddcfa5f0.png)
This test first logs out the user (by clearing the cookie cache). 
This test then navigates to the "Create Listing" page in the app, and asserts that the banner at the top 
is visible and says "WARNING: YOU ARE NOT LOGGED IN. YOU MUST BE LOGGED IN TO CREATE A LISTING"

I also did manual testing to test a few edge cases. 
## 2. NULL check on Chat Objects
## 3. 


# Team work log (describe a log book of all work that team members performed on this project, including times and tasks performed.)
Wednesday, April 13th: ALL GROUP MEMBERS - 3 hours: 

- Decide on a new project to use for this milestone. 
- Decide which issue each person will implement.
- plan implementations
- Work on implementing solutions. 

Thursday, April 14th: Russell Waterhouse - 1 hour: 
- Finish work on issue 1. 
- Manually test issue 1. 
- Request help to use automated tests for issue 1. 

Saturday, April 16th: Russell Waterhouse - 1 hour: 
- Create skeleton for report. 
- Fill in sections of report relevant to issue 1. 

Monday April 18, Nicole Makarowski - 3 hours:
- Research and learn React 
- Finish work on issue 2
- Manually test issue 2
- Fill in sections of report relevant to issue 2