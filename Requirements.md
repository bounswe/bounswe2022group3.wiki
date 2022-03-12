## Glossary

*
*

# Functional Requirements
## User Requirements
### 1.1. ----
* 1.1.1. ----
### 1.2. ----
* 1.2.1. ----

## System Requirements
### 2.1. ----
* 2.1.1. ----
### 2.2. ----
* 2.2.1. ----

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
		* 3.2.4.2.1. Users shall be able to generate new access tokens either by providing user credentials or an unexpired refresh token.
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