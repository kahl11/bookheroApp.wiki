# Introduction: 
This is a React Native Application for students to upload used textbooks for sale and arrange for in-person sale of the textbooks. 
Screenshots of the app in use are provided below:

<img src="https://user-images.githubusercontent.com/39814909/163694628-79128658-0191-49bf-a612-5435c5a4dfeb.png" width="200"/>
<img src="https://user-images.githubusercontent.com/39814909/163694632-c93d4c5a-543f-4fc9-8f9d-fea9b295a3ad.png" width="200"/>

# Selected issues: 
## 1. Add Feature: Warning to make an account before uploading a listing
- Group Member: Russell Waterhouse
- Description: A user that is not logged in cannot create a listing on this app. However, a user that is not logged in can attempt to create a listing with no warning that this is a requirement.   
The feature is to check if the user is logged in BEFORE they try to create a listing. 
If the user is not logged in, a red banner should display at the top of the screen with the following text:  
"WARNING: YOU ARE NOT LOGGED IN. YOU MUST BE LOGGED IN TO CREATE A LISTING"  

## 2. Fix Bug: Recent Chat information returning NULL
- Group Member: Nicole Makarowski
- Description: Chat page should include list of chats with last sent message and the time the message was sent. The object that retrieved this information would return as NULL and lead to the page attempting to render a NULL object, and the page would crash. This can occur if the bookhero server is down or if it fails to return an object for a given request. To address this, the recent object that holds this information will be initialized as empty strings and implement error catching to address errors when retrieving objects.


## 3. New Posts Widget in homesceen: 
- Group Member: Kevin Ahl
- A design mock of the home screen was created, then the "New Page" widget was create for this ticket. The widget shows the 2 most recent book listings on the home screen and clicking one takes the user to the appropriate listing page.

# Implementation: 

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
In order to prevent the chat page from attempting to render a NULL object, the "recent" object was initialized as an array of two blank strings instead of an empty array. Additionally, when retrieving the data from AsyncStorage, an error check was added in the case a response was not received that set the "recent" object as blank strings. 
![](https://user-images.githubusercontent.com/37052386/163896552-9178c101-bc88-4fec-8fcb-31f65ca945fa.png)
This ensures that the recent object never is NULL, and in the case of failing to retrieve the previous message and time, the webpage will still render, just will not provide this information. 
![](https://user-images.githubusercontent.com/37052386/163893499-9bbaaaf5-0f3d-4137-b061-34be95c1711f.png)
This implementation allows for the webpage to effectively render and show the most recent message and time for each chat. 

## 3. New Posts

The mock was created in figma. There was already a figma project with the colors and fonts set up from when I created this project, so I just needed to decide on what I wanted this feature to look like.

<img src="https://user-images.githubusercontent.com/9000871/163897810-559e78f5-705f-4334-8103-babc3b94f7b9.png" width="200"/>

Once the mock was created the component was created. The endpoints for getting the 6 most recent posts already exists because it is used on the listings page. This endpoint could be reused, and the first 2 results would populate the widget. The api calls happen in a useEffect so that they are only called when the page loads. The rest of the work was creating the components that fit any size display. A new style library was added to assist in this. When the project was created it used vanilla, React Native styling, but there are much are powerful and intuitive design libraries available. The library that was chosen was [Emotion](https://emotion.sh/docs/introduction) which is a library I am familiar with and makes styling a component very similar to handling props like you would with any javascript function.

# Tests
## 1. "Not Logged In" Warning Tests
This feature, because it is largely UI-based, was tested with [Cypress Functional Tests](https://www.cypress.io/). A screenshot of the test is provided below. 
![image](https://user-images.githubusercontent.com/39814909/163694012-338428a2-23dc-4083-9587-28f6ddcfa5f0.png)
This test first logs out the user (by clearing the cookie cache). 
This test then navigates to the "Create Listing" page in the app, and asserts that the banner at the top 
is visible and says "WARNING: YOU ARE NOT LOGGED IN. YOU MUST BE LOGGED IN TO CREATE A LISTING"

I also did manual testing to test a few edge cases. 
## 2. NULL check on Chat Objects
In order to validate that the recent objects function was performing as expected, chats are sent and validated that the most recent message is present as a preview. 
![image](https://user-images.githubusercontent.com/37052386/163919487-6d384ed0-5d2f-40b8-bb30-6fad72acc046.png)
The test first logs in a user, as one must have an account to send a message. Next, a message ("Hello World") is sent to a user, then the chats page is refreshed to validate that this new message appears. This process is then immediately repeated with a different message ("Bye World") to confirm that previous messages/tests are not creating false positives. This test was performed using Cypress Tests in addition to manual testing. 
![image](https://user-images.githubusercontent.com/37052386/163919299-07510ce1-9d48-4c87-8a1e-189192ce126c.png)
The page must be reloaded to show the new message, as data is retrieved when the page is rendered. 
## 3. New Posts
The feature was tested manually first. Then a cypress test was created, which navigates to the home screen, then checks that there are two of the `post-name` objects. Below is a screenshot of the passing test. 

![image](https://user-images.githubusercontent.com/9000871/163898565-686b68c3-06b2-410b-af66-88200f6d192a.png)

# Git Users

Kevin Ahl: kahl-pm (work account) and kahl11

Russel Waterhouse: Russell-Waterhouse 

Nicole Makarowski: nmakarowski

# Team work log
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
- Cypress test for issue 2
- Fill in sections of report relevant to issue 2

Friday April 15, Kevin Ahl - 1 hour:
- Create mock for home screen

Saturday April 16, Kevin Ahl - 2 hours:
- implement new page component
- create test

Monday April 18, Kevin Ahl - 1 hour:
- Review code
- write report