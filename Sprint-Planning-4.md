
## Updated Figma Link
https://www.figma.com/file/Q8BGPoOSwwNQl8cQ3BwHen/Data-Pirates-App-Prototype?node-id=45%3A0

## Link to Trello Board
https://trello.com/b/DL6QL9XR/data-pirates

## Summary of Project

For our project, we would like to create an app that provides a platform for people who want to get connected as mentors and mentees. Users can view profiles and send request mentorship to receive the other's contact information. 

## What we did
We focused on working on the main functionality of the app for this sprint. In our home view, the user profiles who have signed up are rendered in the table view and are clickable to view the individual's profile. The tab view on the bottom is also fully functional to switch between the different views.

The profile view now properly renders the user data retrieved from the LinkedAPI when the user first logged in. There is a button at the bottom of the profile that sends a mentorship request to the user. The mentor-mentee relationship is setup inside the database on Firebase and there is a MentorRequests class to retrieve and update the data.

After milestone 2, we decided to implement matching suggestions between the mentor and mentee. This is done by filling out a questionnaire when an user first signs up and matching the user to a mentor/mentee according to the questionnaire. We have implemented the VC for the questionaire.

## What we plan to do
We plan on focusing on the matching algorithm for the questionnaire this week to prepare for the demo. We also need to finish up the notification view which displays a mentor's current mentees and their mentorship requests.

Our goal by the demo is to have a fully functional workflow from logging in with Linkedin to sending/receiving a mentorship request.




## Pull Requests links:
| Author      | Description | Links|
| ----------- | ----------- |------|
|Suybin| Milestone 2|https://github.com/narrator0/data-pirates-group-project/pull/20|
|Chloe| Milestone 2 update|https://github.com/narrator0/data-pirates-group-project/pull/21|
|Haoh|Update Profile page: fetches profile image url from LinkedIn, prompt user to the questionnaire VC, display user info| https://github.com/narrator0/data-pirates-group-project/pull/22|
|Justin|Adding mentor mentee relation |https://github.com/narrator0/data-pirates-group-project/pull/23|
|Jessica|Display all mentors on home tableview|https://github.com/narrator0/data-pirates-group-project/pull/24|
|Suybin|Updates for notifications page| https://github.com/narrator0/data-pirates-group-project/pull/25|
|Chloe|Adding questionares vc| https://github.com/narrator0/data-pirates-group-project/pull/26|
|Jessica| Store user answer to the questionnair in firebase| https://github.com/narrator0/data-pirates-group-project/pull/27|
|Jessica|Sprint Planning 4 initiate| https://github.com/narrator0/data-pirates-group-project/pull/28|
|Haoh|Public profile| https://github.com/narrator0/data-pirates-group-project/pull/29|

