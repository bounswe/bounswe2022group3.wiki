## Glossary
- **Rule**: While the system fetchs real-time tweets, it specifically queries for the hashtag that have been registered to the system. Those hashtags are called rules. Although this may look like an unnecessary naming since hashtag and rule are the same thing, it is a design choice to be consistent with the Twitter API calls.


# Functional Requirements
## User Requirements

<details>
    <summary><b>1.1. Users</b></summary>

* 1.1.1. Login
   * 1.1.1.1. Users shall login to the system to use any feauture.
   * 1.1.1.2. Users shall be able to log into their account using their email and password combination.
* 1.1.2. Registration
   * 1.2.2.1 Users shall be able to register using a valid and unique email address, name, surname, and a password.
</details>

<details>
    <summary><b>1.2. Chess</b></summary>

* 1.2.1. The user shall be able to create a chess game against the Lichess AI.
   * 1.2.1.1. The user shall be able to choose AI Strength, and color.
   * 1.2.1.2. There should be three choices for color: "white", "black", "random". If the user chooses "random", the server should decide the color.
   * 1.2.1.3. There should be eight AI Strength levels.
* 1.2.2. The user shall be able to make moves on the chessboard.
* 1.2.3. The user shall be able to observe moves made by the AI.
* 1.2.4. The user shall be notified when state of the game changes, namely when the game results in either mate, draw, or stalemate.
* 1.2.5. The user shall be able to list all their previous games.
* 1.2.6. The user shall be able to resume their unfinished games.
   * 1.2.6.1. The user shall be able to resume from the latest state of the game.
* 1.2.7. The user shall be able to view moves of finished games.
   * 1.2.7.1. The user should be able to undo moves as well as go to the next move.
</details>


<details>
    <summary><b>1.3. Currency</b></summary>

* 1.3.1. The user shall be able to fetch currency exchange rates from USD.
   * 1.3.1.1. The user shall be able to get a list of [USD, EUR, TRY, AZN] currency conversions from USD from the UI of the project.
   * 1.3.1.2. The user shall be able to get a list of currency conversions from USD by providing a list of currencies for the endpoint relevant to the process of currency conversion via post request.
* 1.3.2 The user shall be able to convert a unit of currency to some other unit of currency.
   * 1.3.2.1 User shall be able to either use UI or the endpoint of the system by providing `from`, `to` currency strings and `amount` number to convert `number` amount of `from` currency to some unit of `to` currency depending on the exchange rate.

</details>
<details>
    <summary><b>1.4. Verify </b></summary>

* 1.4.1 The user shall be able to verify an email via providing an email address.
* 1.4.2 The user shall be able to save an email via providing an email address.
* 1.4.3 The user shall be able to view email addresses that is previously saved.

</details>

<details>
    <summary><b>1.5. Cryptocurrency </b></summary>

* 1.5.1 The user shall be able to obtain the price of a cryptocurrency.
   * 1.5.1.1 The user shall be able to view the unit price of a cryptocurrency relative to the given currency type.
   * 1.5.1.2 The user shall be able to insert the cryptocurrency id, currency type and the unit price of the cryptocurrency into the database.
* 1.5.2 The user shall be able to get a list view from the UI which shows the 5 most recent database insertions.

</details>

<details>
    <summary><b>1.6. Post</b></summary>

* 1.6.1. The user shall be able to view  all posts from external API.
* 1.6.2. The user shall be able to create post with given username , title and body.
* 1.6.3. The user shall be able to save created post with given username , title and body.

</details>
<details>
    <summary><b>1.7. Tweet</b></summary>

* 1.7.1. The user shall be able to view  previously created rules that the system will listen to.
* 1.7.2. The user shall be able to create new rules.
* 1.7.3. The user shall be able to trigger the system to listen for real time tweets.
* 1.7.4. The user shall be able to get analytics for tweets that are related to the rules they chose.

</details>

<details>
    <summary><b>1.8. Lyrics</b></summary>

* 1.8.1. The user shall be able to search lyrics by providing a search parameter and clicking `Search` button.
* 1.8.2. The user shall be able to see the results of the search in the same page.
* 1.8.3. The user shall be able to see the lyrics by clicking to the `Go >` button or by clicking on the title in the index page or in the saved lyrics page. This action will direct user to a new tab where the lyrics of the song can be seen on genius' site.
* 1.8.4. The user shall be able to save the lyrics by clicking `Save` button.
* 1.8.5. The user shall be able to see the saved lyrics by clicking `Saved Lyrics` button. This action will direct user to a new tab where the saved lyrics of the user can be seen.

</details>
<details>
    <summary><b>1.9. Articles</b></summary>

* 1.9.1. The user shall be able to search articles by providing a keyword and clicking `Search` button.
* 1.9.2. The user shall be able to view the results of the articles found by the keyword.
* 1.9.3. The user shall be able to see to see heading and url of the arcticle found. User shall be able to go to the page of the artcile by using the url provided.
* 1.9.4.User shall be able to provide a start date and an end date to filter the results of articles published between given dates.

</details>

<details>
    <summary><b>1.10. Quiz</b></summary>

* 1.10.1. The user shall be able to create a quiz, choosing following properties of a quiz: number of questions, categories of questions, difficulty of questions.
* 1.10.2. The user shall be able to view all of the quizzes that he/she created.
* 1.10.3. The user shall be able to view questions of a quiz that he/she created.
* 1.10.4. The user shall be able to view all of the quizzes that he/she created.
* 1.10.5. The user shall be able to view available question categories.

</details>

<details>
    <summary><b>1.11. Movies</b></summary>
* 1.11.1. The user shall be able to search the [TheMovieDB](https://www.themoviedb.org) Database by providing a keyword.
* 1.11.2. The user shall be able to add a movie to his/her watchlist by providing the full title of a movie.
* 1.11.3. The user shall be able to view his/her current watchlist.
</details>

## System Requirements

<details>
    <summary><b>2.1. Users</b></summary>

* 2.1.1. The System shall provide an access token that allows users to be authorized to see other pages when login requested.
* 2.1.2. The system shall save user data given in register requests to database.
  * 2.1.2.1. The system shall encrypt passwords with SHA-256 algorithm before saving to db.
</details>

<details>
    <summary><b>2.2. Chess</b></summary>

* 2.2.1. The system shall provide an interface between the client and the Lichess API. So that Lichess API token will not be visible in the client.
* 2.2.2. The system shall save all the games created by the users in the database.
* 2.2.3. The system shall save all the moves made in a game in the database.
* 2.2.4. The system shall save the current status of the game in the database as the game is being played.
* 2.2.5. The system shall ensure that a game is visible to only the user who created it.
* 2.2.6. The system shall ensure that a game can only be played by the user who created it.
* 2.2.7. The system shall ensure that a game can only be streamed by the user who created it.
* 2.2.8. The system should verify if a move made by a user is legal in a game.
</details>

<details>
    <summary><b>2.3. Currency</b></summary>

* 2.3.1. The system shall provide a UI to fetch conversion rates from USD to [USD, EUR, TRY, AZN].
* 2.3.2. The system shall provide the endpoint for fetching rates from USD to given array of currencies in a post request.
* 2.3.3. The system shall provide an interface enabling for conversion of currencies from and to on given amount.
</details>

<details>
    <summary><b>2.4. Verify</b></summary>

* 2.4.1. The system shall check whether the provided email is valid or not via using an external API.
* 2.4.2. The system shall save the provided email to the database.
* 2.4.3. The system shall list the previously saved emails to the screen.

</details>

<details>
    <summary><b>2.5. Cryptocurrency</b></summary>

* 2.5.1. The system shall provide an interface that allows choosing a cryptocurrency type and a currency type.
* 2.5.2 The system shall provide an interface to get the price of the chosen cryptocurrency relative to the chosen currency; to insert the price of a cryptocurrency, currency type and the price of that cryptocurrency relative to the currency type to the database; to view the 5 most recent additions into the database.

</details>

<details>
    <summary><b>2.6. Post</b></summary>

* 2.6.1. The system will provide a UI in list form to get all the posts..
* 2.6.2. The system shall provide an interface to create post with given user name, title and body.
* 2.6.3. The system shall provide an interface to save post with given user name, title and body in database.
</details> 

<details>
    <summary><b>2.7. Tweet</b></summary>

* 2.7.1. The system will provide an interface to view and add rules.
* 2.7.2. The system shall provide an interface to demonstrate analytics via multiple charts.
* 2.7.3. The system shall provide endpoints to view and create rules.
* 2.7.4. The system shall provide endpoints to trigger the system to fetch tweets.
* 2.7.5. The system shall provide endpoints to calculate tweet analytisc.
</details> 

<details>
    <summary><b>2.8. Lyrics</b></summary>

* 2.8.1. The system will provide an interface enter search parameter to search lyrics.
* 2.8.2. The system shall provide an interface to show the results of the search.
* 2.8.3. The system shall provide an interface to show the saved lyrics.
* 2.8.4. The system shall provide endpoints to make the search.
* 2.8.5. The system shall provide endpoints to save lyrics.
* 2.8.6. The system shall provide endpoints to show saved lyrics.
</details> 

<details>
    <summary><b>2.9. Quiz</b></summary>

* 2.9.1. System shall save all quizzes created by a user into database. 
* 2.9.2. System shall ensure that a quiz is only visible to the user created it. 
* 2.9.3. System shall provide an interface to view the users' saved quizzes.
* 2.9.4. System shall provide an interface to view a quiz given its id.
* 2.9.5. System shall provide an interface to choose multiple category, question amount and difficulty for a quiz.
* 2.9.6. System shall provide an endpoint to create a quiz.
* 2.9.7. System shall provide an endpoint to get a quiz.
* 2.9.8. System shall provide an endpoint to get all quizzes of a user.
* 2.9.9. System shall provide an endpoint to get available categories. 

</details>

<details>
    <summary><b>2.10. Articles </b></summary>

* 2.8.1. The system will provide an interface enter search parameter keyword and two optinal parameters end date and start date to search article.
* 2.8.2. The system shall provide an interface to show the results of the search.
* 2.8.3. The system shall provide endpoints to make the search.
* 2.8.4. The system shall provide endpoints to save keywords of the search.
* 2.8.5. The system shall provide endpoints to show saved keywords.
</details> 

<details>
    <summary><b>2.11. Movies </b></summary>
* 2.11.1. The system shall return the matching results after the user makes a search.
* 2.11.2. The system shall add a movie to a user's watchlist when the user provides the movie's title.
* 2.11.3. The system shall return the user's watchlist to the user on demand.
</details> 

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
  <summary><b>3.3. Performance and Reliability</b></summary>

* 3.4.1. The platform shall respond in at most 5 seconds.
* 3.4.2. The platform shall support at least 100 simultaneous user actions. 
* 3.4.3. The platform shall support at least 5000 user accounts. 
* 3.4.5. In case of failure, the platform should be back online in at most 4 hours.
* 3.4.6. The platform should have an uptime of at least 99%.
</details>