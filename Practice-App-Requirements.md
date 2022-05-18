## Glossary


# Functional Requirements
## User Requirements

## System Requirements


# Non-Functional Requirements
<details>
  <summary><b>3.1. Accessibility and Availability</b></summary>

* 3.1.1. The platform shall be accessed via a web application.
	* 3.1.1.1 The web application of the platform shall support modern browsers (Chrome, Firefox, Safari, Opera, Edge).
	* 3.1.1.2 The web application of the platform should be responsive.
* 3.1.2. The platform language shall be English.
* 3.1.3. The platform should support [UTF-8](https://en.wikipedia.org/wiki/UTF-8) character encoding.
</details>

<details>
  <summary><b>3.2. Security</b></summary>

* 3.2.1. Emails shall be valid and unique.
* 3.2.2. Passwords should be at least 8 characters long and contain at least one uppercase letter, one lowercase letter, one number, and one special character.
* 3.2.3. The system shall encrypt passwords when storing them in the database.
* 3.2.4. Users shall not be able to perform actions that are not in the scope of their roles.
	* 3.2.4.1 Users shall not be able to access or modify the data of other users.
	* 3.2.4.2. API endpoints shall be protected with access tokens.
		* 3.2.4.2.1. New access tokens shall be generated in exchange for the user credentials.
* 3.2.5. The platform shall use [HTTPS Protocol](https://en.wikipedia.org/wiki/HTTPS).
* 3.2.6. All inputs provided by the user should be validated in order to mitigate attacks like [SQL injection](https://en.wikipedia.org/wiki/SQL_injection).
</details>

<details>
  <summary><b>3.4. Performance and Reliability</b></summary>

* 3.4.1. The platform shall respond in at most 5 seconds.
* 3.4.2. The platform shall support at least 100 simultaneous user actions. 
* 3.4.3. The platform shall support at least 5000 user accounts. 
* 3.4.5. In case of failure, the platform should be back online in at most 4 hours.
* 3.4.6. The platform should have an uptime of at least 99%.
</details>