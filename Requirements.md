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
### 2.1. ----
* 2.1.1. ----
### 2.2. ----
* 2.2.1. ----
### 2.3. ----
* 2.3.1. ----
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