# Introduction: description of chosen project
# Selected issues: 
 - describe the selected feature(s) and/or bug(s) and the main group member who is responsible for each one (or state if there is joint responsibility)
## 1. Add Feature: Warning to make an account before uploading a listing
- Group Member: Russell Waterhouse
- Description: A user that is not logged in cannot create a listing on this app. However, A user that is not logged in can attempt to create a listing with no warning that this is a requirement.   
The feature is to check if the user is logged in BEFORE they try to create a listing. 
If the user is not logged in, a red banner should display at the top of the screen with the following text:  
"WARNING: YOU ARE NOT LOGGED IN. YOU MUST BE LOGGED IN TO CREATE A LISTING"  

## 2. TODO: 
- Group Member: 
- Description
## 3. TODO: 
- Group Member: 
- Description: 
# Implementation: 
- describe how you implemented the feature or fixed the bug
## 1. Implementation Details: 
## 2. 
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
## 2. 
## 3. 


# Team work log (describe a log book of all work that team members performed on this project, including times and tasks performed.)
