**Date**: 05 April 2022\
**Location**: Zoom \
**Time**: 21:00 - 23:30 \
**Note Taker**: Salim Kemal Tirit 

**Participants**: 
- Arif Akbaba
- Mehmet Gökberk Arslan
- Bilal Aytekin
- Nurlan Dadashov
- Hatice Şule Erkul
- Kadir Ersoy
- Ahmet Kudu
- Muhammet Şen
- Bengisu Takkin
- Burak Yılmaz
- Salim Kemal Tirit
- Mertcan Özkan

# Agenda:
- Reviewing the action items of the last meeting. ([meeting notes](https://github.com/bounswe/bounswe2022group3/wiki/Meeting-Notes-%237-04.04.2022))
- Reviewing class diagrams, their coherence, and related issues in detail.
- Connecting class diagrams.
- Determining the necessary actions for sequence diagrams.

# Discussion Notes
- First, we talked about some topics that are urgent or complicated. 
- `Feedback` Class:
  - First, we reviewed the class diagram of the `Feedback` class. 
  - Issue [#96 Resolving the Feedback/Ratings](https://github.com/bounswe/bounswe2022group3/issues/96) is reviewed.
  - We clarified the feedback mechanism. The last decision is: The `Feedback` mechanism is directly related to the course. This feedback will be a text. Also, each course will have a rating out of five. The rating of the lecturer will be calculated as the average rating of the courses s/he is lecturing. The number of participants in a course will not be significant.
  - A requirement for this feedback and rating system will be written.
  - `Feedback` will be added to the `Attend Course` part of the use case diagram.
  - `Feedback` will be stored in the `Course` class along with the rating.
  - There will be only a rating on the profile page of the `Lecturer`.
- `CourseContent` Class:
  - There will be a `CourseContent` class which will be connected to the `Chapter` class. 
  - Its name was assumed to be `Content` while creating the `Chapter` class so it will be changed to `CourseContent`.
- Use Case Diagram - Manage Content:
  - We talked about the discussion, ask questions, and view questions parts.
  - We decided this part is complicated and needs to be simplified.
- After the discussions above we started connecting the class diagrams. We decided to proceed systematically starting with `User` and as we connected new classes we reviewed that class and also the issue about that class.
- Communication between classes and their relations are resolved.
- `Private` and `Public` are moved to the `Personal Information` class.
- We talked about the parameters of the functions in every class. They need to be in the format of function(\<argument name\>:\<argument type\>) -\> \<return value\> as stated in the previous meeting notes. Some of them were wrong we quickly fixed them. 
- We discussed if there needs to be a `Following Request` when a user wants to follow another user. We decided to postpone this topic to another meeting.
- 
# Action Items
|Action|Assignee|Deadline|Issue|
| --- | --- | --- | --- |
| --- | --- | --- | --- |
| --- | --- | --- | --- |