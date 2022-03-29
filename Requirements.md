## Glossary
- **Account Activation**: Confirmation of an account registration.
- **Achievements**: A record of completed sections and/or courses of a user.
- **Activities**: A record of operations done by a user (e.g. Taken notes, saved notes, following a user, enrolling in a course, etc.).
- **Annotation**: Content referring to some other resource.
- **Bio**: “About me” section of a user.
- **Communication channel**: A platform users can use to get in touch.
- **Course**: Structured educational content that is uploaded by lecturers.
- **Event**: Planned organisation in which the attendees are users of this platform.
- **Geolocation**: The actual location(latitude and longitude) of the user.
- **Interests**: A user’s preferred topics, and courses.
- **Interface**: The graphical platform provided by this application to supply users with ease of use. 
- **Knowledge**: A user’s previous experience consisting of given courses if the user is a lecturer and completed courses if the user is learner.
- **Learner**: The type of user that is enrolled in a course.
- **Lecturer**: User that can create couses, have admin privileges on the courses they created, such as; uploading content, creating events, creating polls. 
- **Note Taking**: The act of recording information.
- **Meeting**: An assembly of users, created by users. 
- **Poll**: A collection of opinions on a chosen matter, taken by learners, created and given by lecturers.
- **Popularity**: A degree of positive and negative opinions on a lecturer, a course, or other content in the application.
- **Prerequsite Course**: A course that is required to take another course.
- **Profile Page**: A page of a user giving information about that user.
- **Public Profile**: A profile page that every user of the application can view.
- **Recommendation**: The component of the application that can provide suggestions according to a user's past activities, interests, and followings.
- **Reputation**: Degree of a lecturer’s past achievements, experience and influence on others.
- **Users**: People who are registered to the application and using it.
- **Semantic resources**: Resources that have correlation between their meaning.
- **Tag**: Identification labels of topics, and courses.

# Functional Requirements
## User Requirements
### 1.1. Account Features
* 1.1.1. Registration
    * 1.1.1.1. Users shall be able to register using a valid and unique e-mail address.
    * 1.1.1.2. Users shall provide a username while registering.
    * 1.1.1.3. Users shall provide a secure password that is longer than 6 characters and contains at least one uppercase and one lowercase letter, one special character, and one number.
    * 1.1.1.4. Users shall choose if they are a lecturer or a learner while registering. 
    * 1.1.1.5. Users shall confirm their e-mail addresses. 
    * 1.1.1.6. Users should provide a phone number to receive messages and notifications. 
    * 1.1.1.7. Users shall need to confirm their phone number if they have provided one.
* 1.1.2. Log In
    * 1.1.2.1. Users shall be able to log into their account using their e-mail and password.
    * 1.1.2.2. Users shall be able to log in using their phone number to log in. 
    * 1.1.2.3. If a user enters wrong password three times while logging in they will need to reset their password using their e-mail or phone number. 
* 1.1.3. Profile
    * 1.1.3.1. Users shall have a profile exclusive for themselves.
	* 1.1.3.2. Users should be able to store their personal information in their profile.
	* 1.1.3.3. Users shall be able to modify their personal information if needed.
	* 1.1.3.4. Users shall be able to choose if their profile will be public or private.
	* 1.1.3.5. Users shall be able to follow other users.
	* 1.1.3.6. Private profiles shall be visible to only followers.
	* 1.1.3.7. Public profiles shall be visible to all users.
	* 1.1.3.8. Users should have their interests and their knowledge in their profile page. 
	* 1.1.3.9. Users should have their activities and achievements in their profile page. 
	* 1.1.3.10. Users shall be able to block other users.
### 1.2. Learner	
* 1.2.1. Learners shall enroll to any course s/he wants to.
* 1.2.2. Learners shall track their own process in any course from their profile page.
* 1.2.3. Learners shall be able to use annotation feature.
* 1.2.4. Learners shall be able to use note taking feature.
* 1.2.5. Learners shall be able to use searching feature.
* 1.2.5. Learners shall be able to use communication tools for asking  
* 1.2.6. Learners shall be able to evaluate the course content and the lecturers performance. 
* 1.2.7. Learners shall be able to attend polls that are opened by lecturers.
* 1.2.8. Learners shall be able to join the attendance list of the event that they would like to participate, for their enrolled classes.
### 1.3. Lecturer
* 1.3.1. Lecturers shall be able to open a course according to their experience.
* 1.3.2. Lecturers shall be able to use searching feature. 
* 1.3.3. Lecturers shall be able to organize and schedule events.
  * 1.3.3.1 If there are not enough participation event should be cancelled.
* 1.3.4. Lecturers shall be able to create a poll, allowed to be filled by the students enrolled in their course.
### 1.4. Search Engine
* 1.4.1. Users shall be able to search for courses by entering keywords.
* 1.4.2. Users shall be able to search the communication channel for questions or discussions by entering keywords.
* 1.4.3. The search results for courses should be ranked according to the user's prescriptions.
	* 1.4.3.1. The user should be able to rank the results according to the teacher's reputation.
	* 1.4.3.2. The user should be able to rank the results according to the user's interest and knowledge.
* 1.4.4. The user shall be able to filter the results.
	* 1.4.3.1. The user shall be able to filter the course results according to the availability of in-person meetings.
	* 1.4.3.1. The user shall be able to filter the discussion channel search results according to topic.

## System Requirements
### 2.1. Profile Page 
* 2.1.1. Learner Profile Page
	* 2.1.1.1. System shall keep a profile page for every user registered as a learner. The page can be edited by the learner.
	* 2.1.1.2. The profile page shall have the following sections:
		* 2.1.1.2.1. Bio
			* 2.1.1.2.1.1. System shall keep an bio section in the profile page written by the learner.
		* 2.1.1.2.2. Achievements
			* 2.1.1.2.2.1. System shall keep an achievement section for each learner.
			* 2.1.1.2.2.2. System shall keep a predefined list of badges that can be earned by learners.
			* 2.1.1.2.2.3. Learners will gain a badge when one the following occurs:
				* 2.1.1.2.2.3.1. When learner completes a course.
				* 2.1.1.2.2.3.2. When learner completes one section of the course.
			* 2.1.1.2.2.4. The system shall allow the course lecturer to add more badges to the badge list.
			* 2.1.1.2.2.5. Achivement page shall be updated when a learner gains a badge.
		* 2.1.1.2.3. Interests
			* 2.1.1.2.3.1. System shall keep an interests’ section in the profile page.
			* 2.1.1.2.3.2. System shall keep a predifened list for the possible interests a learner may have.
				* 2.1.1.2.3.2.1. System shall promote learners to choose from this list to define their interests' .
				* 2.1.1.2.3.2.2. Interests page shall be created based on the selection of learner from this list.
		* 2.1.1.2.4. Activities
			* 2.1.1.2.4.1. System shall keep an activities section for each learner.
			* 2.1.1.2.4.2. Activities page shall be visible by the other users that follow the owner of the profile page.
			* 2.1.1.2.4.3. System shall update the activities page when at least one of the following happens:
				* 2.1.1.2.4.3.1. When learner arranges a meeting or joins one.
				* 2.1.1.2.4.3.2. When a learner completes a course or a section of it. 
				* 2.1.1.2.4.3.3. When learner enrolls in a new course.
				* 2.1.1.2.4.3.4. When learner drops a course.
				* 2.1.1.2.4.3.5. When a learner attends a quiz.
		* 2.1.1.2.5. Monitoring
			* 2.1.1.2.5.1. System shall keep track of the learner process in a course showing the following features:
				* 2.1.1.2.5.1.1. How many sections of a course completed so far.
				* 2.1.1.2.5.1.2. The remaining sections of the course.
				* 2.1.1.2.5.1.3. How many quizes the learner have attended so far for each course.
			* 2.1.1.2.5.2. System shall keep a monitoring page section for every course that the learner takes.
			* 2.1.1.2.5.3. If learner drops a course, its monitoring record shall be erased.
			* 2.1.1.2.5.4. The entire monitoring page shall be visible only to the learner .
			* 2.1.1.2.5.5. A section of the monitoring page that is related to a specific course shall be visible to the lecturer giving the lesson.
	* 2.1.1.3. Following
		* 2.1.1.3.1. System shall keep record of the user profiles that are followed by the user.
		* 2.1.1.3.2. System shall allow the learner to see the following features of a profile:
			* 2.1.1.3.2.1.  Following a lecturer profile
				* 2.1.1.3.2.1.1. Activities
				* 2.1.1.3.2.1.2. Bio
				* 2.1.1.3.2.1.3. Knowledge
				* 2.1.1.3.2.1.4. Interests
				* 2.1.1.3.2.1.5. Feeback Section
				* 2.1.1.3.2.1.6. Monitoring
			* 2.1.1.3.2.2.  Following a learner profile
				* 2.1.1.3.2.2.2.1. Activities
 				* 2.1.1.3.2.2.2.2. Bio
				* 2.1.1.3.2.2.2.3. Achivements
				* 2.1.1.3.2.2.2.4. Interests
	* 2.1.1.4. Privacy 
		* 2.1.1.4.1. The system shall have two options for the visiblity setting of a learner profile:
			* 2.1.1.4.1.1. Public Profile
				* 2.1.1.4.1.1.1. System shall allow other users to see the learners profile if learner opts to choose public profile.
				* 2.1.1.4.1.1.2. System shall allow other non-follower users to see the profile page as if they were a follower of the learner.(see 2.1.1.3.2.2. and 2.1.2.3.2.2.)
			* 2.1.1.4.1.2. Private Profile
				* 2.1.1.4.1.2.1. System shall not  allow other non-follower users to see the learners profile if learner opts to choose private profile.
			* 2.1.1.4.1.3. If the learner blocks another user, that user shall not be able to see the learner's profile page regardless of the profile page setting.

* 2.1.2. Lecturer Profile Page
	* 2.1.2.1. System shall keep a profile page for every user registered as a lecturer. The page can be edited by the lecturer.
	* 2.1.2.2. The profile page shall have the following sections:
		* 2.1.2.2.1. Bio
			* 2.1.2.2.1.1. System shall keep an bio section in the profile page written by the lecturer.
		* 2.1.2.2.2. Knowledge
			* 2.1.2.2.2.1. The system shall keep a knowledge page about the lecturer that is written by lecturer.
		* 2.1.2.2.3. Interests
			* 2.1.2.2.3.1. System shall keep an interest’s section in the profile page written by the lecturer.
			* 2.1.1.2.3.2. System shall keep a predifened list for the possible interests a lecturer may have.
				* 2.1.1.2.3.2.1. System shall promote teachers to choose from this list to define their interests' .
				* 2.1.1.2.3.2.2. Interests page shall be created based on the selection of teacher from this list.
		* 2.1.2.2.4. Activities
			* 2.1.2.2.4.1. System shall keep an activities section for each lecturer.
			* 2.1.2.2.4.2. Activities page shall be visible by the other users that follow the owner of the profile page.
			* 2.1.2.2.4.3. System shall update the activities page when at least one of the following happens:
				* 2.1.2.2.4.3.1. When lecturer arranges a meeting or joins one.
				* 2.1.2.2.4.3.2. When the lecturer opens a new course.
				* 2.1.2.2.4.3.3. When the lecturer closes a course.
				* 2.1.2.2.4.3.4. When the lecturer opens a quiz for one course.
		* 2.1.2.2.5. Monitoring
			* 2.1.2.2.5.1. Following statistics shall be kept by the system about each course:
				* 2.1.2.2.5.1.1. How many learners have enrolled the course.
				* 2.1.2.2.5.1.2.  How many learners have finished the course.
				* 2.1.2.2.5.1.3.  How many learners have dropped the course.
				* 2.1.2.2.5.1.4.  How many learners have attended which quizes of a course.
		* 2.1.2.2.6. Feedback Section
			* 2.1.2.2.6.1. System shall keep a feedback section for each lecturer.
			* 2.1.2.2.6.2. Feedback section shall contain a review point between one to five for ecah course that lecturer gives.
				* 2.1.2.2.6.2.1. This review point shall be the avarage of reviews given by the learners taking the a course of the lecturer.
	* 2.1.2.3. Following
		* 2.1.2.3.1. System shall keep record of the user profiles that are followed by the user.(?)
		* 2.1.2.3.2. System shall allow the lecturer to see the following features of a profile:
			* 2.1.2.3.2.1.  Following a lecturer profile
				* 2.1.2.3.2.1.1. Activities
				* 2.1.2.3.2.1.2. Bio
				* 2.1.2.3.2.1.3. Knowledge
				* 2.1.2.3.2.1.4. Interests
				* 2.1.2.3.2.1.5. Feedback Section
				* 2.1.2.3.2.1.6. Monitoring
			* 2.1.2.3.2.2.  Following a learner profile
				* 2.1.2.3.2.2.2.1. Activities
 				* 2.1.2.3.2.2.2.2. bio
				* 2.1.2.3.2.2.2.3. Achivements
				* 2.1.2.3.2.2.2.4. Interests
	* 2.1.2.4. Privacy 
		* 2.1.2.4.1. The system shall have two options for the visiblity setting of a lecturer profile:
			* 2.1.2.4.1.1. Public Profile
				* 2.1.2.4.1.1.1. System shall allow other users to see the lecturers profile if lecturer opts to choose public profile.
				* 2.1.2.4.1.1.2. System shall allow other non-follower users to see the profile page as if they were a follower of the lecturer.(see 2.1.1.3.2.2. and 2.1.2.3.2.2.)
			* 2.1.2.4.1.2. Private Profile
				* 2.1.2.4.1.2.1. System shall not  allow other non-follower users to see the lecturers profile if lecturer opts to choose private profile.
			* 2.1.2.4.1.3. If the lecturer blocks another user, that user shall not be able to see the lecturer's profile page regardless of the profile page setting.
### 2.2. Communication Channel
* 2.2.1. System shall provide an interface such that users can ask and answer questions.
* 2.2.2. System shall provide a discussion section for any type of user.
	* 2.2.2.1. System should support replying, mentioning and threaded messages.
* 2.2.3. System should support sharing resources and files.

### 2.3. Note Taking
* 2.3.1. The system shall provide learners the ability to create a note taking page.
* 2.3.2. The system shall provide learners the ability to save notes in their profile page.
* 2.3.3. The system shall show the saved notes of the learner in their profile page.
	* 2.3.3.1. The system should provide learners the option to sort notes according to date or popularity.
	* 2.3.3.2. The system should provide learners the option to show previous notes according to filtered systems.
		* 2.3.3.2.1. The note filtered system should enable learners to filter course name or lecturer.
* 2.3.4. The system shall provide learners the ability delete or rearrange note taking page.
* 2.3.5. The system shall provide registered learners the ability to connect notes, annotate and tag them.
* 2.3.6. The system shall provide learners the ability to share their notes with others.

### 2.4. Recommendations
* 2.4.1. The system shall provide a list of recommended courses to learners.
	* 2.4.1.1  The system shall provide learners the option to mark courses in the recommendations list as "not interested".
* 2.4.2. The system shall rank courses that are similar to recently completed courses of the learner, courses that have the learner's previously completed courses as prequisites and courses that are related to the learner's area of interests higher in the recommendations list.
* 2.4.3. The system shall rank the courses of the teachers with high reputation and courses of the learner's previous teachers higher in the recommendations list.
### 2.5. Search Engine
* 2.5.1. For any search, the result shall be broadscale in the sense that the results for any search should include those items that would be returned for another search with nearly synonymous keywords.
* 2.5.2. The search results for courses should adapt to the user, i.e. the default ranking of the results should reflect the user's behavior on the website.
	* 2.5.2.1. The courses that are similar to the user's previous courses should be ranked higher than normal.
	* 2.5.2.2. The courses that are about a topic in which the user has shown interest should be ranked higher than normal.
	* 2.5.2.3. The courses that are similar to those that are taken by the users that the user follow should be ranked higher than normal.
* 2.5.3. The search results for questions and discussions shall be ranked according to date.
* 2.5.4. The notes belonging to and shared with the user shall be searchable.

### 2.6. Annotation
* 2.6.1. System shall support annotating with text, images and URI.
	* 2.6.1.1. System shall support external links in the case that users provide URI.
* 2.6.2. System shall support links that relate to semantic resources about the resource.
* 2.6.3 System shall provide a mechanism such that annotation can be applied to any context.

# Non-Functional Requirements
### 3.1. Accessibility and Availability
* 3.1.1. The platform shall be accessed via both a native Android application and a web application.
	* 3.1.1.1 The web application of the platform shall support modern browsers (Chrome, Firefox, Safari, Opera, Edge).
	* 3.1.1.2 The web application of the platform should be responsive.
* 3.1.2. The platform language shall be English.
* 3.1.3 The platform should support [UTF-8](https://en.wikipedia.org/wiki/UTF-8) character encoding.

### 3.2. Security
* 3.2.1. Emails shall be valid and unique.
* 3.2.2. Passwords should be at least 6 characters long and contain at least one uppercase letter, one lowercase letter, one number, one special character.
* 3.2.3. The system shall encrypt passwords with [SHA-256](https://en.wikipedia.org/wiki/SHA-2) algorithm using a randomly generated salt. Passwords hashes and the respective salt shall be stored in the database.
* 3.2.4. Users shall not be able to perform actions that are not in the scope of their roles.
	* 3.2.4.1 Users shall not be able to access or modify the data of other users.
	* 3.2.4.2. API endpoints shall be protected with access tokens.
		* 3.2.4.2.1. New access tokens shall be generated in exchange for either user credentials or an unexpired refresh token.
* 3.2.5. Some actions, such as account activation, password change, should be allowed only via email confirmation.
* 3.2.6. The platform shall use [HTTPS Protocol](https://en.wikipedia.org/wiki/HTTPS).
* 3.2.7. All inputs provided by the user should be validated in order to mitigate attacks like [SQL injection](https://en.wikipedia.org/wiki/SQL_injection).

### 3.3. Privacy
* 3.3.1. The platform shall comply with the rules specified by [KVKK](https://www.kvkk.gov.tr/) and [GDPR](https://gdpr.eu/).
* 3.3.2. Users shall be able to agree to Terms of Service and Privacy Policy while registering.
* 3.3.3. Processing personal data outside the purpose for collection shall be prohibited.
* 3.3.4. User's personal data shall be deleted as soon as it fulfills its purpose for collection.
* 3.3.5. If the personal data is to be used, the user shall be asked for consent clearly.
* 3.3.6. Users blocked by another user shall be prevented to interact with the user who blocked them and both parties shall not view any page related to each other.

### 3.4. Performance and Reliability
* 3.4.1. The platform shall respond in at most 3 seconds.
* 3.4.2. The platform shall support at least 100 simultaneous user actions. 
* 3.4.3. The platform shall support at least 10000 user accounts. 
* 3.4.4. Database backup should be generated each week.
* 3.4.5. In case of failure, the platform should be back online in at most 2 hours.
* 3.4.6. The platform should have an uptime of at least 99%.

### 3.5. Standards
* 3.5.1. Annotations shall be compliant with the [W3C Web Annotation Data Model](https://www.w3.org/TR/annotation-model/) and follow [W3C standards](https://www.w3.org/standards/).
* 3.5.2. Implementation of geolocation shall obey the guidelines of [W3C GeoInfo](https://www.w3.org/wiki/GeoInfo).
***

***
