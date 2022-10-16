**Date**: 12.10.2022 \
**Location**: Discord\
**Time**: 21:30 - 22:30 \
**Note Taker**: Muhammet Şen

**Participants**: 
- Arif Akbaba
- Mehmet Gökberk Arslan
- Hatice Şule Erkul
- Kadir Ersoy
- Muhammet Şen
- Mertcan Özkan
- Furkan Akkurt
- Ali Berke Özdemir

# Agenda:
- Discussing [suggested changes ](https://github.com/bounswe/bounswe2022group3/issues/258)for requirements 

# Discussion Notes
- We decided to invalide passwords that had been attempted to login incorrectly three times. To inform and warn the user, we should send an email
- We do not have clear requirements for notifications, both in-app and push. There are many cases we can send notifications like:
  - When a user enrolls in a course I have created
  - Follow requests, "... wants to follow you" and "... accepted your follow request"
  - An event is created in one of the courses I am enrolled in
  - An event I had enrolled have been cancelled
- Requirements for admin users are limited to what the super powers of admins are, like removing contents and blocking users. However, we should decide whether admin users have the ability to enroll to courses, open new courses. In other words, do they have normal user functionalities?
- We can remove `reputation` from the glossary, we will use ratings for that purpose
- System requirements of note taking seem like user requirements since most of them start with "The system shall give the ability to user ..." which means "The user shall be able to ..."
- 1.3.1.1 Blocked users shall not be able to view the blocking user’s profile, enroll to their courses, and comment on discussion posts they have created
- add `notes and annotations` to 2.1.3.2
- We can remove 'popularity' from 2.3.3.1 and 'lecturer' from 2.3.3.2.1
- 2.3.6 The system shall support viewing notes of public and followed users on their profiles. The same functionality applies for sharing notes’ links
- We must decide how connecting and taging notes will work. We can design a mechanism similar to forking repositories on GitHub
- 2.5.4 We can just search in the first post’s title and description. Searching in comment should be out of our scope
- 2.5.5 Searching in shared notes is more complicated than it sounds. Searching in user’s own notes should be enough
- Annotation:
  - User shall select a portion of the text and annotate
  - User should be able to turn on and off annotation visibility
  - System - Annotated text portions shall be highlighted to emphasize annotation
- According to the project description, annotations must includes images as well as text and URLs.
- 2.1.2.7.2.1 We shall display number of rates given with the average rate score
- 1.3.8 - remove 'The user shall become the lecturer' part
- 1.1.2.5. Users shall be able to change their password by using the profile settings page. → no need to “by using the profile settings page"
- 2.2.3. The system should support sharing image files
- 1.3.3.2 Users shall be able to make a comment to an existing discussion post.
- 1.3.11 we can add something like "when quota is not full"
- 1.2.1. Users shall have a profile exclusive for themselves → shall have their own profil
- Glossary updates:
  - Course Content -> remove badge part
  - Annotation
  - Badge -> remove 'the thing'
  - Communication channel ->  update as discussion 
  - Geolocation -> The actual location(latitude and longitude) of the event
  - Lecturer -> admin capabilities are not clear
  - Note Taking -> can be more specific to our platform
  - Meeting -> remove definition and from requirements since we already have event
  - Tag -> not clear what tag is, maybe updated as label and be used in notes
- We should find names both for our platform and our group

# Action Items
| Action | Assignee | Deadline | Issue |
| --- | --- | --- | --- |
|Update requirements related to the section 2.6|Furkan Akkurt|16.10.2022 midnight|#269|
|Update requirements related to section 1.1 | Salim Kemal Tirit|16.10.2022 @23.59 | #269 |


