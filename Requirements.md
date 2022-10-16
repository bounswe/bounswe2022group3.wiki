## Glossary
- **Account Activation**: Confirmation of an account registration.
- **Achievements**: A record of completed sections and/or courses of a user.
- **Activities**: A record of operations done by a user (e.g. Taken notes, saved notes, following a user, enrolling in a course, etc.).
- **Admin User:** The type of user, who is responsible for the moderation of the system.
- **Annotation**: Content referring to some other resource.
- **Badge:** The thing users gain when they complete some chapters of courses, or achieve the basic system milestones.
- **Banning a user:** Taking away a user's access to the platform.
- **Bio**: “About me” section of a user.
- **Chapter:** A part of a course that consists of course contents, if a user completes a chapter, that has a badge  they will receive a badge
- **Comment**: A text typed down by users when they reply, mention or thread messages.
- **Communication channel**: A platform users can use to get in touch.
- **Course**: Structured educational content that is uploaded by lecturers.
- **Course Content:** A part of a course that consists of a part of the course material. It can be only text or supported with audiovisual media.
- **Discussion:** A forum-like post inside courses that is used to ask questions or exchange information.
- **Event**: Planned organization in which the attendees are users of this platform.
- **Feedback:** A text consisting of thoughts of enrolled learners of a course  about that course.
- **Geolocation**: The actual location(latitude and longitude) of the user.
- **Interests**: A user's preferred topics and courses.
- **Interface**: The graphical platform provided by this application to supply users with ease of use.
- **Knowledge**: A user's previous experience consisting of given courses if the user is a lecturer and completed courses if the user is learner.
- **Learner**: The type of user that is enrolled in a course.
- **Lecturer**: Users that can create courses and have admin privileges on the courses they created, such as uploading content, creating events and creating polls.
- **Note Taking**: The act of recording information.
- **Meeting**: An assembly of users, created by users.
- **Poll**: A collection of opinions on a chosen matter, taken by learners, created and given by lecturers.
- **Popularity**: A degree of positive and negative opinions on a lecturer, a course, or other content in the application.
- **Prerequisite Course**: A course that is required to take another course.
- **Profile Page**: A page of a user giving information about that user.
- **Public Profile**: A profile page that every user of the application can view.
- **Private Profile**: A profile page that is only visible to that user's followers.
- **Rating:**  A point from 1 to 5, of a course or a user that has created courses.
- **Recommendation**: The component of the application that can provide suggestions according to a user's past activities, interests, and followings.
- **Reputation**: Degree of a lecturer's past achievements, experience and influence on others.
- **Users**: People who are registered to the application and using it.
- **Semantic resources**: Resources that have correlation between their meaning.
- **Tag**: Identification labels of topics and courses.
- **Topic:** A label that describes which category a course belongs to. 

# Functional Requirements
## User Requirements
<details>
  <summary><b>1.1 Account Features</b></summary>
  
* 1.1.1 Registration 	
    *  1.1.1.1. Users shall be able to register using a valid and unique email address, a username, and a password as defined in the security section.
        *  1.1.1.1.1.  Users who are registered by providing their emails shall confirm their accounts via the link sent in the confirmation email.
    *  1.1.1.2. Users shall be able to register using their Google account.
* 1.1.2 Log In
    * 1.1.2.1. Users shall be able to log into their account using their email and password combination.
    * 1.1.2.2. Users shall be able to log into their account using their Google account (if they have previously completed 1.1.1.2.).
    * 1.1.2.3.  If a user enters their password wrong three times while logging in their password will be invalidated. They will receive a warning email containing a link to reset their password.
    * 1.1.2.4. Users shall be able to reset their password via email verification.
* 1.1.3 Log Out
    * 1.1.3.1 Users shall be able to log out of their account.
</details>

<details>
  <summary><b>1.2. Profile</b></summary>
  
* 1.2.1. Users shall have their own profiles.
* 1.2.2. Users shall be able to use the features of their profile page. (described in 2.1.2.)
</details>

<details>
  <summary><b>1.3. User Actions</b></summary>

- 1.3.1. Users shall be able to block other users. (described in 3.3.6)
    - 1.3.1.1 Blocked users shall not be able to view the blocking user’s profile, enroll to their courses, and comment on discussion posts they have created.
- 1.3.2. Users shall be able to follow other users. (described in 2.1.3)
- 1.3.3. Users shall be able to use the discussion channel of the courses they enrolled in. (described in 2.2.)
    - 1.3.3.1. Users shall be able to open a discussion post to ask questions.
    - 1.3.3.2. Users shall be able to make a comment to an existing discussion post.
- 1.3.4. Users shall be able to use note taking features.
    - 1.3.4.1. Users shall be able to create notes.
    - 1.3.4.2. Users shall be able to save notes in their profile page.
    - 1.3.4.3. Users shall be able to view their saved notes on their profile page.
        - 1.3.4.3.1. Users should be able to sort notes according to date.
        - 1.3.4.3.2. Users should be able to filter notes by course name.
    - 1.3.4.4. Users shall be able to delete or edit their notes.
    - 1.3.4.5. Users shall be able to connect, annotate and tag notes.
    - 1.3.4.6. Users shall be able to share their notes with other users.
- 1.3.5. Users shall be able to use the search engine (described in 2.5.)
- 1.3.6. Users shall be able to use the annotation features. (described in 2.6.)
    - 1.3.6.1. User shall select a portion of the text to annotate.
    - 1.3.6.2. User should be able to turn on and off annotation visibility.
- 1.3.7. Users shall be able to enroll to any course they want to.
- 1.3.8. Users shall be able to open a course in any subject and they don't need to provide any document regarding their experience on the topic.
    - 1.3.8.1. Lecturers shall be able to create polls, allowed to be filled by the students enrolled in their course. The anonymity and/or the obligation of the poll shall be decided by the lecturer and declared to the students.
    - 1.3.8.2. Lecturers shall be able to organize and schedule events. The scope of the event depends on the lecturer's initiative. It can be face-to-face or online.
    - 1.3.8.3. The lecturer shall have the right to edit details (date/time, title, description, location, quota) of the event.
    - 1.3.8.4. The lecturer shall have the right to cancel the event.
- 1.3.9. Users shall be able to delete their accounts.
- 1.3.10. Users shall be able to change their password.
- 1.3.11. Users shall be able to join the attendance list of the event that they would like to participate, for their enrolled classes, in the case that quota is not full.
- 1.3.12. Users shall be able to give feedback, consisting of a compulsory rating point between one to five and an optional text explaining their thoughts, to the classes they have enrolled in.
- 1.3.13. Users shall be able to comment on the course chapters, to discuss about the content.
- 1.3.14. Guest users shall be able to view available courses on the site and their details like title, description and rating.

</details>

<details>
  <summary><b>1.4. Admin User</b></summary>

* 1.4.1. Admins shall be able to ban users for inappropriate behaviors.
* 1.4.2. Admins shall be able to delete inappropriate comments and articles.
</details>

## System Requirements
<details>
  <summary><b>2.1. Profile Page</b></summary>

* 2.1.1. The system shall keep a profile page for every user registered that can also be edited by the user.
* 2.1.2. The profile page shall have the following sections:
	* 2.1.2.1. Bio
		* 2.1.2.1.1. The system shall keep a bio section in the profile page written by the user.
	* 2.1.2.2. Achievements
		* 2.1.2.2.1. The system shall keep an achievement section for each user.
		* 2.1.2.2.2. The system shall keep a predefined list of badges that can be earned by a user.
		* 2.1.2.2.3. Users will gain a badge when one the following occurs: a learner completes a course, a learner completes one section of the course, a lecturer opens a new course and a lecturer receives a review point that is greater than 4. (see 2.1.2.7.2.)
		* 2.1.2.2.4. The system shall allow a lecturer to add more badges to the badge list of the course they created.
		* 2.1.2.2.5. Achievement page shall be updated when a user gains a badge.
	* 2.1.2.3. Interests
		* 2.1.2.3.1. The system shall keep an interests section in the profile page.
		* 2.1.2.3.2. The system shall keep a predefined list for the possible interests a user may have.
			* 2.1.2.3.2.1. The system shall promote users to choose from this list to define their interests.
			* 2.1.2.3.2.2. Interests page shall be created based on the selections of a user from this list.
	* 2.1.2.4. Activities
		* 2.1.2.4.1. The system shall keep an activities section for each user.
		* 2.1.2.4.2. Activities page shall be visible to the users that follow the owner of the profile page.
		* 2.1.2.4.3. The system shall update the activities page when at least one of the following happens: a learner joins a meeting, a learner completes a course or a section of it, a learner enrolls in a new course, a learner drops a course or a learner attends a quiz.
		* 2.1.2.4.4. The system shall update the activities page when at least one of the following happens: if a user is also a lecturer in a course, the lecturer arranges a meeting or joins one, the lecturer opens a new course, the lecturer closes a course or the lecturer opens a quiz for one course.
	* 2.1.2.5. Monitoring
		* 2.1.2.5.1. The system shall keep track of the learner process in a course showing the following features: how many sections of a course completed so far, the remaining sections of the course and how many quizzes the learner have attended so far for each course.
		* 2.1.2.5.2. The system shall keep a monitoring page section for every course that the learner takes.
		* 2.1.2.5.3. If a learner drops a course, their monitoring record shall be deleted.
		* 2.1.2.5.4. If a user is also a lecturer, the following statistics shall be kept by the system about each course that the user gives: how many users have enrolled in the course, how many users have completed the course, how many users have dropped the course and how many users have attended which quizzes of a course.
	* 2.1.2.6. Knowledge
		* 2.1.2.6.1. The system shall keep a knowledge section in the profile page.
		* 2.1.2.6.2. The system shall keep a predefined list for the possible knowledge a user may have.
			* 2.1.2.6.2.1. The system shall promote users to choose from this list to define their knowledge.
			* 2.1.2.6.2.2. Knowledge page shall be created based on the selections of a user from this list.
	* 2.1.2.7. Rating
		* 2.1.2.7.1. The system shall keep a rating point between one to five for each user that is a lecturer.
			* 2.1.2.7.2.1. The rating point shall be the average of the ratings of the courses that a user gives.
* 2.1.3. Following
	* 2.1.3.1. The system shall keep records of user profiles that are followed by the user.
	* 2.1.3.2. The system shall allow a follower of a user to see the following features of a profile: achievements, monitoring, interests, knowledge, bio and activities.

* 2.1.4. Privacy
    * 2.1.4.1. Users shall be able to change their privacy settings. A user shall have a public or a private profile. (described in 3.3.6.)
</details>

<details>
  <summary><b>2.2. Communication Channel</b></summary>

* 2.2.1. The system shall provide an interface such that users can ask and answer questions.
* 2.2.2. The system shall provide a discussion section for any type of user inside a course.
	* 2.2.2.1. The system should support replying, mentioning and threaded messages to create a comment.
* 2.2.3. The system should support sharing resources and files.
</details>

<details>
  <summary><b>2.3. Note Taking</b></summary>

- 2.3.1 The system shall provide a notes section in profile. Notes of the user will be categorized according to related courses and course chapters.
- 2.3.2 The system shall support viewing notes of public and followed users on their profiles. Similarly notes reached by shared links should be visible if only the sharing end is public or followed.
- 2.3.3 The system shall provide registered learners the ability to connect, annotate and tag notes.

</details>

<details>
  <summary><b>2.4. Recommendations</b></summary>

* 2.4.1. The system shall provide a list of recommended courses to learners.
	* 2.4.1.1  The system shall provide learners the option to mark courses in the recommendations list as "not interested".
* 2.4.2. The system shall rank courses that are similar to recently completed courses of the learner, courses that have the learner's previously completed courses as prerequisites and courses that are related to the learner's area of interests higher in the recommendations list.
* 2.4.3. The system shall rank the courses of the lecturers with high reputation and courses of the learner's previous teachers higher in the recommendations list.
</details>

<details>
  <summary><b>2.5. Search Engine</b></summary>

* 2.5.1. For any search, the result shall be broadscale in the sense that the results for any search should include those items that would be returned for another search with nearly synonymous keywords.
* 2.5.2. Courses shall be searched by entering keywords.
* 2.5.3. The search results for courses should adapt to the user, i.e. the default ranking of the results should reflect the user's behavior on the website.
	* 2.5.3.1. The courses that are similar to the user's previous courses should be ranked higher than other courses.
	* 2.5.3.2. The courses that are about a topic in which the user has shown interest should be ranked higher than other courses.
	* 2.5.3.3. The courses that are similar to those that are taken by the users that the user follows should be ranked higher than other courses.
* 2.5.4. Communication channel for discussions shall be searched by entering keywords. Those results shall be ranked according to date.
* 2.5.5. The notes belonging to and shared with a user shall be searchable.
* 2.5.6. It shall be possible to sort the results from newest to oldest or oldest to newest.
* 2.5.7. The system shall provide filtering of search results.
	* 2.5.7.1. The system shall provide filtering on the course results according to the availability of in-person meetings.
	* 2.5.7.2. The system shall provide filtering on the discussion channel search results according to topic.
	* 2.5.7.3. The system shall provide filtering on the results according to date.
</details>

<details>
  <summary><b>2.6. Annotation</b></summary>

* 2.6.1. The system shall support annotating with text, images and URI.
	* 2.6.1.1. The system shall support external links in the case that users provide URI.
* 2.6.2. The system shall support links that relate to semantic resources about the resource.
* 2.6.3. The system shall provide a mechanism such that annotation can be applied to any note or course content.
* 2.6.4. The system shall highlight annotated text portions to emphasize annotation.
</details>

<details>
  <summary><b>2.7. Notifications</b></summary>

* 2.7.1. The system shall provide in-app and push notifications.
* 2.6.2. The system shall send notifications to the users if any of the following happens: a course they have created has a new user enrolled, an event is created and/or cancelled in a course they are enrolled in, another users follows or requests to follow them, and a user they have sent following request accepts their request. 
</details>

# Non-Functional Requirements
<details>
  <summary><b>3.1. Accessibility and Availability</b></summary>

* 3.1.1. The platform shall be accessed via both a native Android application and a web application.
	* 3.1.1.1 The web application of the platform shall support modern browsers (Chrome, Firefox, Safari, Opera, Edge).
	* 3.1.1.2 The web application of the platform should be responsive.
* 3.1.2. The platform language shall be English.
* 3.1.3 The platform should support [UTF-8](https://en.wikipedia.org/wiki/UTF-8) character encoding.
</details>

<details>
  <summary><b>3.2. Security</b></summary>

* 3.2.1. Emails shall be valid and unique.
* 3.2.2. Passwords should be at least 6 characters long and contain at least one uppercase letter, one lowercase letter, one number and one special character.
* 3.2.3. The system shall encrypt passwords with the [SHA-256](https://en.wikipedia.org/wiki/SHA-2) algorithm using a randomly generated salt. Passwords' hashes and their respective salts shall be stored in the database.
* 3.2.4. Users shall not be able to perform actions that are not in the scope of their roles.
	* 3.2.4.1 Users shall not be able to access or modify the data of other users.
	* 3.2.4.2. API endpoints shall be protected with access tokens.
		* 3.2.4.2.1. New access tokens shall be generated in exchange for either user credentials or an unexpired refresh token.
* 3.2.5. Some actions, such as account activation or password change, should be allowed only via email confirmation.
* 3.2.6. The platform shall use the [HTTPS Protocol](https://en.wikipedia.org/wiki/HTTPS).
* 3.2.7. All input provided by a user should be validated in order to mitigate attacks like [SQL injection](https://en.wikipedia.org/wiki/SQL_injection).
</details>

<details>
  <summary><b>3.3. Privacy</b></summary>

* 3.3.1. The platform shall comply with the rules specified by [KVKK](https://www.kvkk.gov.tr/) and [GDPR](https://gdpr.eu/).
* 3.3.2. Users shall agree to the Terms of Service and Privacy Policy while registering.
* 3.3.3. Processing personal data outside the purpose of collection shall be prohibited.
* 3.3.4. A user's personal data shall be deleted as soon as it fulfills its purpose for collection.
* 3.3.5. If personal data is to be used, the user shall be asked for their consent clearly.
* 3.3.6. The system shall have two options for the visibility setting of a user profile:
    * 3.3.6.1. Public Profile: The system shall allow other users to see a user's profile if the user opts to choose the public profile option.
    * 3.3.6.2. Private Profile: The system shall not allow other non-follower users to see a user's profile if the user opts to choose the private profile.
</details>

<details>
  <summary><b>3.4. Performance and Reliability</b></summary>

* 3.4.1. The platform shall respond in at most 3 seconds.
* 3.4.2. The platform shall support at least 100 simultaneous user actions. 
* 3.4.3. The platform shall support at least 10000 user accounts. 
* 3.4.4. Database backup should be generated each week.
* 3.4.5. In case of failure, the platform should be back online in at most 2 hours.
* 3.4.6. The platform should have an uptime of at least 99%.
</details>

<details>
  <summary><b>3.5. Standards</b></summary>

* 3.5.1. Annotations shall be compliant with the [W3C Web Annotation Data Model](https://www.w3.org/TR/annotation-model/) and follow [W3C standards](https://www.w3.org/standards/).
* 3.5.2. Implementation of geolocation shall obey the guidelines of [W3C GeoInfo](https://www.w3.org/wiki/GeoInfo).
</details>
