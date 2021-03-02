
## Updated Figma Link
https://www.figma.com/file/Q8BGPoOSwwNQl8cQ3BwHen/Data-Pirates-App-Prototype?node-id=45%3A0

## Link to Trello Board
https://trello.com/b/DL6QL9XR/data-pirates

## Summary of Project

For our project, we would like to create an app that provides a platform for people who want to get connected as mentors and mentees. Users can view profiles and send request mentorship to receive the other's contact information. 

## What we did

After Milestone 1 Meeting, we decided to oriented our app goal to be connecting people to mentorship. We will not do the chat feature, and users will only be allowed to create an account via their LinkedIn profiles.

We also added a new VC called "notification" to notify users when they have a mentor/mentee request, providing a list of current mentors/mentees the user have and a list of pending requests sent to them. For more information on how the page should look, please check our figma page.

Hao, Chloe, and Subin then worked on creating the new design and fixing the front-end for our app. Justin and Jessica set up the access to retrieve LinkedIn information and database to store user data.

Our magical moment will be a pre-filled- user profile for first-time user. After users sign in for the first time, We will display a pre-filled profile where information were retrieved from their LinkedIn Account. If time allowed, we may also implement a matching system that prompt users to choose keywords during the sign up to auto-generate profiles on the Home screen that match their preferences. 

## What we plan to do

Our goal by Sunday is to (1) fully complete Sign in, Home, and Setting and (2) display User Profile properly by the our Sunday standup meeting. A more detailed work distribution is the following:

1. Subin and Chloe should implement the new design and features on xcode for the front end, including all VC views and the navigation bar on the bottom. 
2. Justin and Jessica should retrieve the correct user data from the database to display such information on the front end. They should also set up security and getting the user data to be displayed on a user profile after a user signs up with their LinkedIn for the first time. (AKA, the magical moment)
3. Hao should implement the Setting Page and parts of User Profile page (e.g. a symbol on the page that distinguish a "mentor" from a "mentee"), and then help Justin and Jessica complete the backend codes to retrieve user data safely from database.

Our goal by Milestone 2 is to be able to demo functioning pages (all except the "Notification" page). 

## Pull Requests links:
| Author      | Description | Links|
| ----------- | ----------- |------|
|  Haoh    |   Update milestone1    | https://github.com/narrator0/data-pirates-group-project/pull/2#issue-577273765|
| Subin  |    Update frontend element for sign in and sign up |https://github.com/narrator0/data-pirates-group-project/pull/3#issue-577310052|
| Subin | Update frontend element for sign in and sign up | https://github.com/narrator0/data-pirates-group-project/pull/4#issue-578135585|
|Justin|Dependency pods for firebase and GoogleService-Info.plist to connect firebase app to xcode app | https://github.com/narrator0/data-pirates-group-project/pull/5#issue-578235128|
|Jessica|Added a UI button on the front-end to redirect to a WebViewController that prompts user to sign in with their LinkedIn profile. Fetch data from LinkedIn using access token and store each user's profile|https://github.com/narrator0/data-pirates-group-project/pull/6#issue-579068246|
|Justin|Linkedin login and user data streamed to firebase firestore|https://github.com/narrator0/data-pirates-group-project/pull/7#issue-579674011|
|Chloe| Add profile and home page frontend|https://github.com/narrator0/data-pirates-group-project/pull/8#issue-579916893|
|Jessica| Update sprint planning #3 | https://github.com/narrator0/data-pirates-group-project/pull/9#issue-580648403|
|Subin|Create transitions between views and finished some part of autolayout|https://github.com/narrator0/data-pirates-group-project/pull/10#issue-581185579|
|Subin|Create transitions between views and finished some part of autolayout|https://github.com/narrator0/data-pirates-group-project/pull/11#issue-581250126|
|Subin|Create transitions between views and finished some part of autolayout|https://github.com/narrator0/data-pirates-group-project/pull/12#issue-581261876|
|Subin|Create transitions between views and finished some part of autolayout|https://github.com/narrator0/data-pirates-group-project/pull/13#issue-581266626|
|Chloe|Add scrolling profile page and tab bar for homepage and profile page|https://github.com/narrator0/data-pirates-group-project/pull/15#issue-581611991|
|Subin|Update for Notification page (mentor)|https://github.com/narrator0/data-pirates-group-project/pull/16#issue-581808597|
|Subin|Update for Notification page (mentor)|https://github.com/narrator0/data-pirates-group-project/pull/17#issue-581812231|
|Haoh|Transition to FirstTimeLoginViewController for first-time user. Update user login backend storage | https://github.com/narrator0/data-pirates-group-project/pull/18#issue-582292902|
|Haoh|Remove all .swift files and info.plist from the outer directory|https://github.com/narrator0/data-pirates-group-project/pull/19|

