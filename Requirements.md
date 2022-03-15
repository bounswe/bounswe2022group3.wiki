## Glossary

*
*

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
### 1.2. Learner	
* 1.2.1. Learners shall enroll to any course s/he wants to.
* 1.2.2. Learners shall track their own process in any course from their profile page.
* 1.2.3. Learners shall be able to use annotation feature.
* 1.2.4. Learners shall be able to use note taking feature.
* 1.2.5. Learners shall be able to use searching feature.
* 1.2.5. Learners shall be able to use communication tools for asking  
* 1.2.6. Learners shall be able to evaluate the course content and the lecturers performance. 
* 1.2.7. Learners shall be able to attend polls that are opened by lecturers.
### 1.3. Lecturer
* 1.3.1. Lecturers shall be able to open a course according to their experience.
* 1.3.2. Lecturers shall have a profile that is open to all users which shows their experience and their reputation.
* 1.3.3. Lecturers shall be able to use searching feature. 
* 1.3.4. Lecturers shall be able to use scheduling meetings and preparing events feature.
* 1.3.5. Lecturers shall be able to use opening poll feature. 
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
* 2.1.1. Student Profile Page
	* 2.1.1.1. System shall keep a profile page for every user registered as a student. The page can be edited by the student.
	* 2.1.1.2. The profile page shall have the following sections:
		* 2.1.1.2.1. Bio
			* 2.1.1.2.1.1. System shall keep an bio section in the profile page written by the student.
		* 2.1.1.2.2. Achievements
			* 2.1.1.2.2.1. System shall keep an achievement section for each student.
			* 2.1.1.2.2.2. Achievements section shall be updated by the system when:
				* 2.1.1.2.2.2.1. Student completes a course.
				* 2.1.1.2.2.2.2. When student completes one section of the course.
		* 2.1.1.2.3. Interests
			* 2.1.1.2.3.1. System shall keep an interest’s section in the profile page written by the student.
		* 2.1.1.2.4. Activities
			* 2.1.1.2.4.1. System shall keep an activities section for each student.
			* 2.1.1.2.4.2. Activities page shall be visible by the other users that follow the owner of the profile page.
			* 2.1.1.2.4.3. System shall update the activities page when at least one of the following happens:
				* 2.1.1.2.4.3.1. When student arranges a meeting or joins one.
				* 2.1.1.2.4.3.2. When a student completes a course or a section of it. (Achivement?)
				* 2.1.1.2.4.3.3. When student enrolls in a new course.
				* 2.1.1.2.4.3.4. When student drops a course.
		* 2.1.1.2.5. Monitoring
			* 2.1.1.2.5.1. the system shall keep track of the student process in a course showing the following features:
				* 2.1.1.2.5.1.1. How many sections of a course completed so far.
				* 2.1.1.2.5.1.2. The remaining sections of the course.
			* 2.1.1.2.5.2. the system shall keep a monitoring page section for every course that the student takes.
			* 2.1.1.2.5.3. if student drops a course, its monitoring record shall be erased.
			* 2.1.1.2.5.4. The entire monitoring page shall be visible only to the student.
			* 2.1.1.2.5.5. A section of the monitoring page that is related to a specific course shall be visible to the teacher giving the lesson.
	* 2.1.1.3. -Following
		* 2.1.1.3.1. System shall keep record of the user profiles that are followed by the user.(?)
		* 2.1.1.3.2. System shall allow the student to see the following features of a profile:
			* 2.1.1.3.2.1.  -Following a teacher profile
				* 2.1.1.3.2.1.1. Activities
				* 2.1.1.3.2.1.2. Bio
				* 2.1.1.3.2.1.3. Knowledge
				* 2.1.1.3.2.1.4. Interests
			* 2.1.1.3.2.2.  -Following a student profile
				* 2.1.1.3.2.2.2.1. Activities
 				* 2.1.1.3.2.2.2.2. bio
				* 2.1.1.3.2.2.2.3. Achivements
				* 2.1.1.3.2.2.2.4. Interests
* 2.1.2. Teacher Profile Page
	* 2.1.2.1. System shall keep a profile page for every user registered as a teacher. The page can be edited by the student.
	* 2.1.2.2. The profile page shall have the following sections:
		* 2.1.2.2.1. Bio
			* 2.1.2.2.1.1. System shall keep an bio section in the profile page written by the teacher.
		* 2.1.2.2.2. Knowledge
			* 2.1.2.2.2.1. The system shall keep a knowledge page about the teacher that is written by teacher.
		* 2.1.2.2.3. Interests
			* 2.1.2.2.3.1. System shall keep an interest’s section in the profile page written by the teacher.
		* 2.1.2.2.4. Activities
			* 2.1.2.2.4.1. System shall keep an activities section for each teacher.
			* 2.1.2.2.4.2. Activities page shall be visible by the other users that follow the owner of the profile page.
			* 2.1.2.2.4.3. System shall update the activities page when at least one of the following happens:
				* 2.1.2.2.4.3.1. When teacher arranges a meeting or joins one.
				* 2.1.2.2.4.3.2. When the teacher opens a new course.
				* 2.1.2.2.4.3.3. When the teacher closes a course.
		* 2.1.2.2.5. Monitoring
			* 2.1.2.2.5.1. Following statistics shall be kept by the system about each course:
				* 2.1.2.2.5.1.1. How many students have enrolled the course.
				* 2.1.2.2.5.1.2.  How many students have finished the course.
				* 2.1.2.2.5.1.3.  How many students have dropped the course.
			* 2.1.2.2.5.2. Monitoring  section shall be visible by all users.
	* 2.1.2.3. -Following
		* 2.1.2.3.1. System shall keep record of the user profiles that are followed by the user.(?)
		* 2.1.2.3.2. System shall allow the student to see the following teachers of a profile:
			* 2.1.2.3.2.1.  -Following a teacher profile
				* 2.1.2.3.2.1.1. Activities
				* 2.1.2.3.2.1.2. Bio
				* 2.1.2.3.2.1.3. Knowledge
				* 2.1.2.3.2.1.4. Interests
			* 2.1.2.3.2.2.  -Following a student profile
				* 2.1.2.3.2.2.2.1. Activities
 				* 2.1.2.3.2.2.2.2. bio
				* 2.1.2.3.2.2.2.3. Achivements
				* 2.1.2.3.2.2.2.4. Interests

### 2.2. Communication Channel
* 2.2.1. System shall provide an interface such that users can ask and answer questions.
* 2.2.2. System shall provide a discussion section for any type of user.
	* 2.2.2.1. System should support replying, mentioning and threaded messages.
* 2.2.3. System should support sharing resources and files.

### 2.3. Note Taking
* 2.3.1. The system shall provide learners the ability to create a note taking page.
* 2.3.2. The system shall provide learners the ability to save notes in their profile page.
* 2.3.3. The system shall show the saved notes the learner in their profile page.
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
* 3.3.2. Users shall accept the privacy policy of the platform during registration.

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
