**Date**:  21.12.2022\
**Location**: Discord\
**Time**: 21:00 - 22:00\
**Note Taker**: Kadir Ersoy

**Participants**:
- Burak Yılmaz
- Kadir Ersoy
- Furkan Akkurt

# Agenda

- Planning next week for final milestone.

# Discussion Notes

- We need to implement
  - Annotation microservice
    - Annotation db will be moved to another machine, it will configured to have a small backend which will provide get set functions
  - Recommendation System - Furkan Akkurt
    - Recommended spaces:
      - We will use interest tags of user to make recommendations
        - Recommend spaces that have the same tags with our user
        - We can use the semantic API on the interests to increase our chances of finding matching spaces.
      - We need to add not interested option to recommended spaces
        - We will populate a not_interested tags list and filter out the previously explained recommendation results using it.
    - Popular spaces: Spaces that have high rating with high rating count, also high resource count.
  - Semantic Search - Burak Yılmaz
    - We may use this api `https://www.datamuse.com/api/` to extract related keywords for a search keyword
      - The API has a rel_trg option which produces 
        - trg | "Triggers" (words that are statistically associated with the query word in the same piece of text.) | cow → milking
        - Other options can be used, must be examined

    - Then we can acquire search results for both the given keyword and  the related keywords
      - Mongo db has $text search which we can use to query our db with these words
  - Activities - Kadir Ersoy
    - We will have activities list for each user that stores activities log of user themselves and the users
    - On the case of this events happening: Create resource/topic/space/discussion/enrollment/event
      - We will add the event to activities list of user itself and the followers
  - Notifications - Kadir Ersoy
    - In-app/Push notifications
      - Event is coming
      - My resource got comments
      - My discussion got comments
    - Push notifications must be handled using firebase.
  - Handle predefined interests list
    - Users interests list will be populated by joined spaces.
  - Space rating - Gokberk Arslan
    - We need to have a rate endpoint for spaces, very similar to rate resource endpoint.


# Action Items

|Action|Assignee|Deadline|Issue|
| --- | --- | --- | --- |

