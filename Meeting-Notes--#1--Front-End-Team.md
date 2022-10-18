**Date**:  17.10.2022\
**Location**: Zoom \
**Time**: 21:30 - 23:00\
**Note Taker**:  Mertcan Özkan

**Participants**: 
- Arif Akbaba
- Nurlan Dadashov
- Mertcan Özkan
- Ali Berke Özdemir

# Agenda:
- Determining the design of the user interface.
- Determining the general flow of the user interface.
- Determining the pages of the application.
- Distributing the work between team members.

# Discussion Notes
- First we decided on the general design of the user interface and how it should be structured according the [meeting notes #18](https://github.com/bounswe/bounswe2022group3/wiki/Meeting-Notes-%2318-16.10.2022). Then we discussed the general flow of the application based on two user types: registered user and guest user. We discussed what pages will these users see when they are using our app and what pages should they go to when they perform certain actions. You can see the general flow and descriptions of the pages that will be implemented for milestone #1 below:
 ### Pages to be implemented:
#### Login and registration page:
- Login page is the page that user sees when user wants login to an already existing account. If user does not have an account, user can go to the registration page via login page. 
#### Home page
- In this page, both guest and registered users can see the courses that are recommended by the system. Here, users can browrse new courses that are available. Also this page is the landing page for guest user when they first enter our application.
#### My courses page 
- This is page that can only be accessed by registered users. This page shows the courses that user has already enrolled to. Also this page is the landing page for registered and logged in users when they first enter our application.
#### Course details page
- This is page that can only be accessed by registered users. Here, user can see the details of the course that user has already enrolled to. The user can see the chapters of the course with the contents in them , discussion forum of the course and notes that user has taken on this course. 

#### Course Summary Page 
- This page gives the summary of a course. Unlike the course details page, this page is also visible to guest users. Here, users can see a brief description of the course, information about the lecturer giving the course, the rating of the course and names and total number of chapters in the course. This page basically gives a summary of the course before user decides to enroll to it.
#### Profile page 
- This is the profile page of the registered user. Only users that are logged in and registered can see their profile page.

 ### Flow of the guest user:
  - When guest user first enters the application, user will see the home page. Here user will see a list of courses offered by our system. When user clicks on one of the courses, user will be directed to course summary page. This page will also have an enroll button. If clicked, the users will be directed to login page. If user does not have a account yet, registration page can be accesses via login page.
 ### Flow of the registered user:
  - When registered user logges in, user will see the my courses page. If user clicks one of these courses, system will direct the user to course details page. User might also want to look for new courses. In this case, the user can search a specific course using the search bar on top the page or go to the home page for browsing new courses. Either case(?) user will be directed to home page, system showing the found coureses for user. If user clicks on one the found courses, user will be directed to course summary page like in the case of the guest user. But now when user clicks the enroll button, user will be enrolled to course, my courses page wll be updated. 
  - registered users can also check their profile page via the navigation bar on top of home page and my courses page.(?)

# Action Items
|Action|Assignee|Deadline|Issue|
| --- | --- | --- | --- |
| Implementation of course summary/details page | Mertcan Özkan | 22.10.2022 | - |
| Implementation of registraion/login page | Nurlan Dadashov| 22.10.2022 | - |
| Implementation of home/my courses page | Berke Özdemir | 22.10.2022 | -|
| Implementation of profile page | Arif Akbaba | 22.10.2022  | -|