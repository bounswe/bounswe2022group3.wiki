**Date**: 01 April 2022\
**Location**: Zoom \
**Time**: 20.00 - 22:30 \
**Note Taker**: Kadir Ersoy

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
- Requirements Review
- Going over Software Design Assignment
# Discussion Notes
- We read the Design Assignment.
- Looked through previous years' use case, class and sequence diagrams, discussed what is critique to accomplish doing the assignment.
- Due to TA feedback, issue templates will be created and used for the future issues.
- For the topic of User Requirements, 
  - User Requirements [Draft]() of last week will be transferred to its wiki page, already reviewed by TA.
  - Admin user requirements will be specified.
  - Privacy related requirements will be moved from Profile section in System to Privacy subsection of Non-functional Requirements.
  - User Requirements' subsection titles will be transformed to drop-down content, to make it more organized.
- Use Case ideas written down together, brainstorming.
  - > There were some confusion about whether we should have sub-classes for user (Lecturer, Learner) and distribute different actions for each one or single user class containing both actions for Lecturer and Learner.
    > Decision: Single User Class
      > - Question: If we have a single User class and defined actions of both student and lecturer allowed to do in it, how do we avoid students of a course to accomplish actions of the lecturer for the same course?
  - Distributed Use Case topics among team, all will be produced in the same environmnet(LucidChart) to maintain consistency and coordination between them. Also each one will be discussed and brought together at the Monday meeting.

  -  > Register / Sign Up, Create Profile (Kadir)
  -  > Login / Sign in (Salim)
  -  > View Profile, Edit  Profile(Mertcan)
  -  > Create Courses(Arif)
  -  > Enroll to Courses(Gökberk)
  -  > Create Discussion Post (Ahmet)
  -  > Manage Course
  -  > - Add Content (Bengisu)
  -  > - Create Event (Nurlan)
  -  > - Create Poll (Burak)
  -  > Search (Bilal )
  -  > View Course Content (Sule Erkul)
  -  > Create a Note (Muhammet Sen)
- Class types were discussed, some fundamental classes written down and distributed among team to come up with the basic details. More classes and details will be added after coming up with the Use Cases and reviewing all of them together to before starting on Sequence Diagrams.
  - > User (Kadir)
  - > Personal Information (Mertcan)
  - > Course(Arif)
  - > Event(Nurlan)
  - > Discussion
  - > - Post(Ahmet)
  - > - Comment(Gökberk)
  - > Achievement (Sule)
  - > Notes(Muhammet)
  - > Poll(Burak)
  - > Enrollment (Muhammet)
  - > Services
  - > - EmailService (Bengisu)
  - > - AuthorizationService(Salim)
  - > - NotificationService (?)
  - > - SearchService (Bilal)

Please also review this weeks [Customer Meeting Notes](https://github.com/bounswe/bounswe2022group3/wiki/Meeting-Notes-%236-30.03.2022---Customer-Meeting)

# Action Items
|Action|Assignee|Deadline|Issue|
| --- | --- | --- | --- |
| Document Meeting notes of Week 5 | Kadir Ersoy | 02.04.2022 @15.00 |  |
| Readjusting the requirements to make it openable-closable | Ahmet Kudu | 05.04.2022 @23.59 |  |
| The draft of the User requirements will be added to the requirements. | Bengisu Takkin, Salim Kemal Tirit | 05.04.2022 @23.59 |  |
| The privacy part will be removed from the profile part. Instead "A user shall change privacy settings." will be added. | Nurlan Dadashov | 05.04.2022 @23.59 |  |
| Documentation of the requirements will be adjusted to make requirements openable-closable. | Muhammet Şen | 05.04.2022 @23.59 |  |
| Revising the Requirements | Hatice Şule Erkul | 05.04.2022 @23.59 |  |