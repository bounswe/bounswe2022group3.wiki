## Glossary

*
*

# Functional Requirements
## User Requirements
### 1.1. ----
* 1.1.1. ----
### 1.2. ----
* 1.2.1. ----
### 1.3. ----
* 1.3.1. ----
### 1.4. ----
* 1.4.1. ----
### 1.5. Search Engine
* 1.5.1. Users shall be able to search for courses by entering keywords.
* 1.5.2. Users shall be able to search the communication channel for questions or discussions by entering keywords.
* 1.5.3. The search results for courses should be ranked according to the user's prescriptions.
	* 1.5.3.1. The user should be able to rank the results according to the teacher's reputation.
	* 1.5.3.2. The user should be able to rank the results according to the user's interest and knowledge.
* 1.5.4. The user shall be able to filter the results.
	* 1.5.3.1. The user shall be able to filter the course results according to the availability of in-person meetings.
	* 1.5.3.1. The user shall be able to filter the discussion channel search results according to topic.

## System Requirements
### 2.1. Profile Page -[will be modified](https://github.com/bounswe/bounswe2022group3/issues/24)-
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
* 2.3.1. The system shall provide learner to create a note taking page.
* 2.3.2. The system shall provide learner to save notes in profile page.
* 2.3.3. The system shall show saved notes in learners profile page.
	* 2.3.3.1. The system should provide learner to sort notes according to date or popularity.
	* 2.3.3.2. The system should provide learner to show previous notes according to filtered systems.
		* 2.3.3.2.1. The note filtered system should provide learner to filter course name or lecturer.
* 2.3.4. The system shall provide learner delete or rearrange note taking page.
* 2.3.5. The system shall provide registered learner to connect notes, annotate and tag them.
* 2.3.6. The system shall provide learner to share note with others.

### 2.4. Recommendations
(ADD areas of interest --> Show recommendations according to them)
* 2.4.1. Users shall receive course recommendations based on their previous courses.
	* 2.4.1.1. The courses that are similar to recently completed courses of the user should be higher in the recommendations list.
	* 2.4.1.2. The courses that have the user's previously completed courses as prequisites should be higher in the recommendations list.
	* 2.4.1.3. The courses of the teachers with high reputation should be higher in the recommendations list.
* 2.4.2. Users shall receive course recommendations based on the teachers that have given lectures to them before.
	* 2.4.2.1. The courses of the teachers with high reputation should be higher in the recommendations list. (Remove/adjust duplicate with more expliticism).
* 2.4.3.  (Should change to system perspective) Users shall receive previous course based recommendations and previous teacher based recommendations seperately.
### 2.5. Search Engine
* 2.5.1. For any search, the result shall be broadscale in the sense that the results for any search should include those items that would be returned for another search with nearly synonymous keywords.
* 2.5.2. The search results for courses should adapt to the user, i.e. the default ranking of the results should reflect the user's behavior on the website.
	* 2.5.2.1. The courses that are similar to the user's previous courses should be ranked higher than normal.
	* 2.5.2.2. The courses that are about a topic in which the user has shown interest should be ranked higher than normal.
	* 2.5.2.3. The courses that are similar to those that are taken by the users that the user follow should be ranked higher than normal.
* 2.5.3. The search results for questions and discussions shall be ranked according to date.
* 2.5.4. The notes belonging to and shared with the user shall be searchable.

### 2.5. Annotation
* 2.5.1. System shall support annotating with text, images and URI.
	* 2.5.1.1. System shall support external links in the case that users provide URI.
* 2.5.2. System shall support links that relate to semantic resources about the resource.
* 2.5.3 System shall provide a mechanism such that annotation can be applied to any context.

# Non-Functional Requirements
### 3.1. Accessibility and Availability
* 3.1.1. The platform shall be accessed via both a native Android application and a web application.
	* 3.1.1.1 The web application of the platform shall support modern browsers (Chrome, Firefox, Safari, Opera, Edge).
	* 3.1.1.2 The web application of the platform should be responsive.
* 3.1.2. The platform language shall be English.
* 3.1.3 The platform should support [UTF-8](https://en.wikipedia.org/wiki/UTF-8) character encoding.

### 3.2. Security
* 3.2.1. Emails shall be valid and unique.
* 3.2.2. Passwords should be at least 8 characters long and contain at least one uppercase letter, one lowercase letter, one number, one special character.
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
