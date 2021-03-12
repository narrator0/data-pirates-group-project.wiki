
## Updated Figma Link
https://www.figma.com/file/Q8BGPoOSwwNQl8cQ3BwHen/Data-Pirates-App-Prototype?node-id=45%3A0

## Link to Trello Board
https://trello.com/b/DL6QL9XR/data-pirates

## Summary of Project

For our project, we would like to create an app that provides a platform for people who want to get connected as mentors and mentees. Users can view profiles and send request mentorship to receive the other's contact information. 

## What we did
For this sprint, we implemented the matching algorithm for the questionnaire that users will encounter when they first sign up to use our app. The users are asked to fill out optional information about themselves to be displayed on their profile and then pick their preferences for the mentorship. After a match has been found, the mentee can send a request to the mentor to accept. We added an extra banner on the top of the app after the request is sent to notify the mentee that action is completed. Then, mentee would be redirected to the home page.

We also finished the notification view page. This page now successfully display the requests a mentor receives from prospective mentees. Once a mentor accepts the request, the mentee should immediately be displayed in the above table cell under "current mentees." We now have the full functionality of the flow of the app from login/sign up with a LinkedIn Account to matching and building a mentorship.


## What we plan to do
Now that we have a full functioning app, we are planning to add extra features to create more magical moment for our app as our last push before the final submission. The first feature we would like to include is the location. We plan to change the home view to allow users to find other users within a certain distance. The users should be able use a filter to do so. This will be an additional magical moment where the user is able to discover mentors by proximity in case they find such feature useful. Instead of using real-time location of every user, our method of implementation will log every user's last login location on gps in the backend and compare the data to current user's login location. 

Additionally, we are also creating a redirection to the actual LinkedIn app after a mentorship is built. Mentors and mentees should be able to visit each other's profile and see a "Chat on LinkedIn" button instead of the existing "Request Mentorship" button we have, which redirects the user to the profile owner's actual LinkedIn account and chat on the app. The purpose of this function is to make the communication between mentors and mentees flow more smoothly.


## Pull Requests links:
| Author      | Description | Links|
| ----------- | ----------- |------|
| Haoh | Add test generator |https://github.com/narrator0/data-pirates-group-project/pull/30|
| Jessica | Store and Display mentor/mentee info in QuestionnaireVC |https://github.com/narrator0/data-pirates-group-project/pull/31|
| Haoh | Feature/matching |https://github.com/narrator0/data-pirates-group-project/pull/32|
| Haoh | Set default value for UIViewPicker |https://github.com/narrator0/data-pirates-group-project/pull/33|
| Chloe | Fix/spacing home view  |https://github.com/narrator0/data-pirates-group-project/pull/34|
| Haoh | Fix authentication flow |https://github.com/narrator0/data-pirates-group-project/pull/35|
| Subin | change features |https://github.com/narrator0/data-pirates-group-project/pull/36|
| Justin | Notification page |https://github.com/narrator0/data-pirates-group-project/pull/37|
| Chloe | Frontend/fix warnings |https://github.com/narrator0/data-pirates-group-project/pull/38|
| Chloe | fix warnings in all VCs |https://github.com/narrator0/data-pirates-group-project/pull/39|
| Justin | Notification page |https://github.com/narrator0/data-pirates-group-project/pull/40|
| Justin | Notification page |https://github.com/narrator0/data-pirates-group-project/pull/41|
| Haoh | Fix/project settings |https://github.com/narrator0/data-pirates-group-project/pull/42|
| Subin | auto layout and add constraints |https://github.com/narrator0/data-pirates-group-project/pull/43|
| Chloe | Add request for mentorship in congrats VC |https://github.com/narrator0/data-pirates-group-project/pull/44|
| Chloe | fix frontend bugs |https://github.com/narrator0/data-pirates-group-project/pull/45|
| Jessica | add Sprint Planning 5 wiki |https://github.com/narrator0/data-pirates-group-project/pull/46|
