**Date**: 11.10.2022 \
**Location**: BM B1 and Discord\
**Time**: 15:00 - 17:00 \
**Note Taker**: Muhammet Şen

**Participants**: 
- Arif Akbaba
- Mehmet Gökberk Arslan
- Nurlan Dadashov
- Hatice Şule Erkul
- Kadir Ersoy
- Muhammet Şen
- Burak Yılmaz
- Salim Kemal Tirit
- Mertcan Özkan
- Furkan Akkurt
- Ali Berke Özdemir

# Agenda:
- Discussing [suggested changes ](https://github.com/bounswe/bounswe2022group3/issues/258)for requirements 
- Discussing [suggested changes ](https://github.com/bounswe/bounswe2022group3/issues/259)for designs and mockups

# Discussion Notes
- Annotations can only contain texts. We will not support uploading files to annotations. Moreover, user can add a URL but there will not be a special case for urls other than changing text's color to blue, like [https://google.com]()
- Annotations will be based on W3C standarts, we can emphasize this on the definition in glossary
- Discussions of a course will be only visible to users that have been enrolled to that course.
- We have used `event` and `meeting` keywords interchangeably. For the sake of simplicity, we should use `event` keyword for those cases. 
- We have talked with our customer to clarify note taking functionality. All of the requirements regarding note taking should be updated according to:
  - Notes can be related to courses as well as chapters.
  - Notes of a user will be displayed in their profile page's notes section and will be categorized according to courses. After clicking on a course's notes, notes will be displayed according to different chapters.
- We can have a discussion section after end of each chapter for users to comment and discuss about that specific chapter.
- Prerequisite concept will be removed, both from glossary and requirements
- Achievements definition in glossary -> change sections to chapter
- Badges will be given when user completes a chapter and completes a course.
- Badges related to lecturers will be given when user opens a new course, arranges an event, and creates a quiz.
- 1.1.2.5 and 1.3.10 are literally the same item, we will remove the former.
- We can use an external service to have videos in course's contents. We will have a discussion about this.
- We must find a name both for our group (farewell Group 3) and our platform.
- Events can be online or face-to-face. There is no need to have private-public field.
- Guest user shall be able to see list of courses in the homepage and details of those courses like title, description, and rating
- We have formed 3 sub-groups for the implementation:
  - **Frontend**: Nurlan Dadashov, Ali Berke Özdemir, Mertcan Özkan, Arif Akbaba
  - **Mobile**: Muhammet Şen, Salim Kemal Tirit, Hatice Şule Erkul, Bilal Aytekin
  - **Backend**: Burak Yılmaz, Kadir Ersoy, Mehmet Gökberk Arslan, Furkan Akkurt
- We should start working on our project plan
- Interests and knowledge of a user will be asked during the registration process
- Following a public user would act like the follow request had accepted simultaneously, following a private user would send a notification to the user
- We will discuss connecting and sharing notes with customer in our next meeting
- Requirements and suggestions:
  - **1.1.2.4.** Users shall be able to reset their password via email verification by clicking Forget Password button. -> No need to specify the text of the button.
  - **3.4.1** The platform shall respond in at most 3 seconds -> We can indicate that the platform will response to **any request **in 3 seconds
  - **2.6.3** The system shall provide a mechanism such that annotation can be applied to any context. -> Context is notes and course content
  - **1.1.1.1.1** Users who are registered by providing their emails shall confirm their accounts via clicking the link sent in the confirmation email -> no need to `clicking` word
  - **2.1.2.3.2.2** Interests page shall be created based on the selections of a user from this list -> `interest page` should be `interest section`
  - **2.1.2.4.3** The system shall update the activities page when at least one of the following happens: a learner joins a meeting, a learner completes a course or a section of it, a learner enrolls in a new course, a learner drops a course or a learner attends a quiz -> remove quiz part
  - **2.1.2.4.4** The system shall update the activities page when at least one of the following happens: if a user is also a lecturer in a course, the lecturer arranges a meeting or joins one, the lecturer opens a new course, the lecturer closes a course or the lecturer opens a quiz for one course -> remove closing a course part

# Action Items
| Action | Assignee | Deadline | Issue |
| --- | --- | --- | --- |
|Update requirements related to the section 2.6|Furkan Akkurt|16.10.2022 midnight|#269|
|Update requirements related to section 1.1 | Salim Kemal Tirit|16.10.2022 @23.59 | #269 |

