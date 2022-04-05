**Date**: 01 April 2022\
**Location**: Zoom \
**Time**: 20.00 - 22:30 \
**Note Taker**: Muhammet Şen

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

# Agenda
- Status of the requirements, updates over the last week
- Reviewing use case diagrams
- Reviewing and checking coherence of class diagrams

# Discussion Notes
- We had several questions and proposals regarding the user requirements under [#63](https://github.com/bounswe/bounswe2022group3/issues/63). 
    - We talked about what default ranking strategy for courses, notes, and discussuons should be. We decided that newest first will be our default ranking.
    - We clarified the definition of `topic` in our platform. Courses will have `topic` fields provided by the lecturer. Moreover, users will have interests and topics they want to learn more about. We can use this relationship to improve our recommendation system. A few examples for topic: Computer Vision, Psychology, Web Development.
    - We must add a requirement for logging out to user requirements.
    - We can improve our requirements by providing references between different items. 
- Progress Tracking
    - We will track a user's progress in a course by using the chapters provided by the course lecturer. Course lecturer will create chapters while creating content for the course. When user completes a chapter, `Enrollment` class will be aware of it and set progress accordingly.
    - Tracking progress of a user is integrated with `Achievement` class. Hence, we need to make sure they do not overlap.
- Personal Information Class
    - Users should be able to give feedback to a course they attend to. Moreover, they may want to give feedback to the course lecturer instead of the course. Hence we need to add requirements, design diagrams for feedbacks. A feedback must have an owner, content, and targeted course/user.
- Course Class
    - We decided that notes should live under `Enrollment` class instead of `Course` class. However, courses will have public notes that can be viewed by anyone.
    - Course requirements can be a list of labels and topics with addition to a text written by the lecturer.
- Discussion
    - Comments of a discussion will live under that discussion. Discussion will have a list of comment ids.
-  We must add corresponding requirements to each use case diagram
- We need a class to represent relationship between a course and course lecturer. It will be similar to how `Enrollment` class behave.
- Use case diagram for creating content will slightly change. A course lecturer shall be able to create a chapter and add the content to it. Moreiver, lecturer may add badges to a specific chapter.
- Use case diagram for viewing and enrolling to a course will be improved by changing the order of events. A user who is not enrolled to a course will be able to see course description and public notes prepared by other users.
- There will be two types of events as public and private. When a course lecturer creates an event, there will be an option for making the event public or private. If an event is private, lecturer will provide  a list of possible participants and only the users in that list will be able to join to the event.
- We will prepare a use case diagram for viewing the results of a poll
- We have decided that notes can be public as well as private. 
- 
# Action Items
|Action|Assignee|Deadline|Issue|
| --- | :---: | :---: | :---: |
| Overlap of Enrollment and Achievements Classes  | Şule Erkul and Muhammet Şen | 05.04.2022 | [#97](https://github.com/bounswe/bounswe2022group3/issues/97) |
| Resolving the Feedback/Ratings  | Mertcan Özkan | 05.04.2022 |  [#96](https://github.com/bounswe/bounswe2022group3/issues/96)|
| Adding corresponding requirements to use case issues | Everyone | 06.04.2022 | - |
| Class diagram for Feedback | --- | 06.04.2022 | --- |
| Use case diagram for Feedback | --- | 06.04.2022 | --- |
| Adding `Chapter` to both glossary and requirements | --- | 06.04.2022 | --- |
| Class diagram for `Chapter` | --- | 06.04.2022 | --- |
| Use case diagram for viewing the results of a poll | Burak Yılmaz | 06.04.2022 | --- |
| --- | --- | --- | --- |

