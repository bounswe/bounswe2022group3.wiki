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
- Issue templates will be created and used for the future issues.
- For the topic of User Requirements, 
  - User Requirements [Draft](https://github.com/bounswe/bounswe2022group3/issues/60#issuecomment-1083128851) of last week will be transferred to its wiki page, already reviewed by TA.
  - Admin user requirements will be specified.
  - Privacy related requirements will be moved from Profile section in System to Privacy subsection of Non-functional Requirements.
  - User Requirements' subsection titles will be transformed to drop-down content, to make it more organized.
- Use Case ideas written down together, brainstorming.
  - > There were some confusion about whether we should have sub-classes for user (Lecturer, Learner) and distribute different actions for each one or single user class containing both actions for Lecturer and Learner.
      > - Decision: Single User Class
      > - Question: If we have a single User class and defined actions of both student and lecturer allowed to do in it, how do we avoid students of a course to accomplish actions of the lecturer for the same course?
  - Distributed Use Case topics among team, all will be produced in the same environmnet(LucidChart) to maintain consistency and coordination between them. Also each one will be discussed and brought together at the Monday meeting.

    <details>
      <summary>Use Cases</summary>
  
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
</details>


- Class types were discussed, some fundamental classes written down and distributed among team to come up with the basic details. More classes and details will be added after coming up with the Use Cases and reviewing all of them together to before starting on Sequence Diagrams.
  <details>
    <summary>Class Diagrams</summary>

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
</details>

- There will be a meeting on **04.04.2022 Monday 20:00** to review and coordinate Design works.
- **Please also review this week's [Customer Meeting Notes](https://github.com/bounswe/bounswe2022group3/wiki/Customer-Meeting-Notes-%232-30.03.2022) for other Action Items of this week.**

# Action Items
|Action|Assignee|Deadline|Issue|
| --- | --- | --- | --- |
| Document Meeting notes of Week 5 | Kadir Ersoy | 02.04.2022 @15.00 | [#65](https://github.com/bounswe/bounswe2022group3/issues/65) |
| Issue templates will be created | Ahmet Kudu | 03.04.2022 @23.59 | [#70](https://github.com/bounswe/bounswe2022group3/issues/70)  |
| Admin User Requirements will be documented | Ahmet Kudu | 03.04.2022 @23.59 |  |
| Use Case - "Register / Sign Up, Create Profile" | Kadir Ersoy | 03.04.2022 @23.59 | [#79](https://github.com/bounswe/bounswe2022group3/issues/79) |
| Use Case - "Login / Sign in" | Salim Kemal Tirit | 03.04.2022 @23.59 | [#91](https://github.com/bounswe/bounswe2022group3/issues/91) |
| Use Case - "View Profile, Edit Profile" | Mertcan Özkan | 03.04.2022 @23.59 | [#80](https://github.com/bounswe/bounswe2022group3/issues/80) |
| Use Case - "Create Courses" | Arif Akbaba | 03.04.2022 @23.59 | [#83](https://github.com/bounswe/bounswe2022group3/issues/83) |
| Use Case - "Enroll to Courses" | Mehmet Gökberk Arslan | 03.04.2022 @23.59 |  |
| Use Case - "Create Discussion Post" | Ahmet Kudu | 03.04.2022 @23.59 | [#93](https://github.com/bounswe/bounswe2022group3/issues/93) |
| Use Case - "Add Content(Manage Course)" | Bengisu Takkin | 03.04.2022 @23.59 | [#75](https://github.com/bounswe/bounswe2022group3/issues/75) |
| Use Case - "Create Event(Manage Course)" | Nurlan Dadashov | 03.04.2022 @23.59 | [#68](https://github.com/bounswe/bounswe2022group3/issues/68)  |
| Use Case - "Create Poll(Manage Course)" | Burak Yılmaz | 03.04.2022 @23.59 | [#66](https://github.com/bounswe/bounswe2022group3/issues/66) |
| Use Case - "Search" | Bilal Aytekin | 03.04.2022 @23.59 |[#81](https://github.com/bounswe/bounswe2022group3/issues/81)|
| Use Case - "View Course Content" | Şule Erkul | 03.04.2022 @23.59 | [#71](https://github.com/bounswe/bounswe2022group3/issues/71) |
| Use Case - "Create a Note" | Muhammet Şen | 03.04.2022 @23.59 | [#78](https://github.com/bounswe/bounswe2022group3/issues/78) |
| Class Diagram - "User" | Kadir Ersoy | 03.04.2022 @23.59 |  |
| Class Diagram - "Personal Information" | Mertcan Özkan | 03.04.2022 @23.59 |  |
| Class Diagram - "Course" | Arif Akbaba | 03.04.2022 @23.59 |  |
| Class Diagram - "Event" | Nurlan Dadashov | 03.04.2022 @23.59 | [#69](https://github.com/bounswe/bounswe2022group3/issues/69)  |
| Class Diagram - "Post(Discussion)" | Ahmet Kudu | 03.04.2022 @23.59 | [#95](https://github.com/bounswe/bounswe2022group3/issues/95) |
| Class Diagram - "Comment(Discussion)" | Mehmet Gökberk Arslan | 03.04.2022 @23.59 |  |
| Class Diagram - "Achievement" | Şule Erkul | 03.04.2022 @23.59 | [#72](https://github.com/bounswe/bounswe2022group3/issues/72) |
| Class Diagram - "Note" | Muhammet Şen | 03.04.2022 @23.59 | [#84](https://github.com/bounswe/bounswe2022group3/issues/84) |
| Class Diagram - "Poll" | Burak Yılmaz | 03.04.2022 @23.59 | [#67](https://github.com/bounswe/bounswe2022group3/issues/67) |
| Class Diagram - "Enrollment" | Muhammet Şen | 03.04.2022 @23.59 | [#88](https://github.com/bounswe/bounswe2022group3/issues/88) |
| Class Diagram - "EmailService" | Bengisu Takkin | 03.04.2022 @23.59 | [#77](https://github.com/bounswe/bounswe2022group3/issues/77) |
| Class Diagram - "AuthorizationService" | Salim Kemal Tirit | 03.04.2022 @23.59 | [#94](https://github.com/bounswe/bounswe2022group3/issues/94)  |
| Class Diagram - "SearchService" | Bilal Aytekin | 03.04.2022 @23.59 |[#82](https://github.com/bounswe/bounswe2022group3/issues/82)|