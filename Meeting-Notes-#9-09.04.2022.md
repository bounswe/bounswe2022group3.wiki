**Date**: 09 April 2022\
**Location**: Zoom \
**Time**:  22.00 - 00.20 (10.04.2022) \
**Note Taker**: Şule Erkul

**Participants**: 
- Arif Akbaba
- Mehmet Gökberk Arslan
- Bilal Aytekin
- Nurlan Dadashov
- Hatice Şule Erkul
- Kadir Ersoy
- Muhammet Şen
- Bengisu Takkin
- Burak Yılmaz
- Salim Kemal Tirit
- Mertcan Özkan

# Agenda:
- Reviewing the first drafts of sequence diagrams.
- Going over Use Case Diagrams and Class Diagrams.


# Discussion Notes
- **Use Case Diagram**
  - We've had some confusion about the use of extends and includes arrows in the use case diagram previously. We discussed about their usage. 
    - We will update the arrows in the use case diagram if needed. Usage of the arrows will be reviewed again. 
  - In the use case diagram, we forgot to add Follow user and Block user cases. It will be updated. 
  - Use case diagram issues should be updated, because most of them don't include the corresponding requirements in the issue description. We don't need to reopen closed ones but their desription should be edited. 
  - In `View Discussion Forum` part of the use case diagram, we decided to change word `post` with the word `discussion` to prevent any misunderstanding and keep the terms we use consistent. They were used interchangeably before.

- **Class Diagrams** 
  - We discussed about the different versions of constructors in the current verison of the class diagrams. There is a need of standardization. We decided on some conventions:
     - Every class should have a constructor. 
         - This constructor's name will be the name of the class.
         - It will not return anything.
         - Example : `User(user_name:string, user_email:string)`
     - All classes have `getter` and `setter` methods, they are implicit. No need to write them in class diagrams. 
     - The use of other standart methods, `delete`, `update`, `view` and `create`, in class diagrams will be discusssed in the next meeting. We didn't decide if they should be written in the diagram or not.
     - The methods that interact with the database should return `bool` not `void`. This does not apply to service classes.
     - As mentioned before, variables will be written using snake case and methods will be written in camel case. 
  - We decided to add `deleteCourseContent` method in both `Chapter` class and `CourseContent` class.
  - We decided to change the class of `createEvent` method. It will be moved to `Course` class from `User` class.
  - We decided that the relations between classes should be reviewed and corrected according to the T.A.'s suggestions. 
  - We decided to remove `AuthorizationService` class.
  - We decided to add `isBanned` field into the User class.
  - The relation between `SearchService` and other classes should be drawn.
  - The `UserService` class and `EmailService` class has some overlaps and they are unclear. We decided that Kadir, Bengisu and Muhammed should prepare a solution to that problem, and we will go over their solution next time. 

- **Sequence Diagrams**

  - We reviewed the sequence diagrams that are ready. Our feedback for each diagram is written below.

  - Create Custom Badge Diagram (mentioned in [#101](https://github.com/bounswe/bounswe2022group3/issues/101))
    - As a first step `Course` object should be called, then it will call the `Content` object and the `Badge` object will be created, added to the database.
   - `getChapter` method could be used in this diagram.

  - Search and Filter Diagram (mentioned in [#105](https://github.com/bounswe/bounswe2022group3/issues/105))
    - Sorting will be optional and added as an argument to the methods.

  - Registration and Sign Up Diagram (mentioned in [#107](https://github.com/bounswe/bounswe2022group3/issues/107))
    - Email Service and User Service has some overlaps. These will be discussed by Kadir, Bengisu, and Muhammed. Then they will explain what they are proposing as a solution to the overlaps in the next meeting.

  - Create Event Diagram (mentioned in [#109](https://github.com/bounswe/bounswe2022group3/issues/109))
    - The class that has `CreateEvent` method will be changed. Therefore, this diagram should be updated according to that change. 
    - The `Authorization Service` and the `Notification Service` will be removed.
    - After Kadir, Bengisu, and Muhammed, have updated the EmailService then it could be added here, we will discuss it later. 

  - Create Course Diagram (mentioned in [#112](https://github.com/bounswe/bounswe2022group3/issues/112))
    - Return value of the constructor will be shown as the object that is created in the diagrams. This diagram will be updated accordingly. 

  - Enrolling into a Course Diagram (mentioned in [#116](https://github.com/bounswe/bounswe2022group3/issues/116))
    - At the start of the sequence, `User` class should be invoked using `enroll` method.
    - Then `User` class will invoke Enrollment class using constructor. 

  - Poll Actions Diagram (mentioned in [#117](https://github.com/bounswe/bounswe2022group3/issues/117))
    - `createPoll` method will be moved to the `Course` class from the `User` class. Because of that, this diagram should be updated.
    - `Class` keywords will be removed from the diagram to maintain consistency across all of our sequence diagrams.
    - This diagram will be divided into 3 parts for each use case. 

  - Admin Actions Diagram (mentioned in [#118](https://github.com/bounswe/bounswe2022group3/issues/118))
    - `deleteCouseContent` method should be added into `CourseContent` class.
    - There is a need for `isBanned` field in `User` class.
    - This diagram will be divided into 3 parts for each use case. 

  - Managing Notes Diagram (mentioned in [#119](https://github.com/bounswe/bounswe2022group3/issues/119))
    - The types of the variables should be written.
    - This diagram will be divided into 4 parts for each use case. 

  - Editing Profile Page Diagram (mentioned in [#120](https://github.com/bounswe/bounswe2022group3/issues/120))
    - There is no need to show authorization in the diagram. 

- **Requirements**
  - We reviewed the updated glossary and requirements.
  - We decided that Feedback section should be added to the System Requirements. 
  - We decided that Knowledge section [2.1.2.6.](https://github.com/bounswe/bounswe2022group3/wiki/Requirements) inside the profile page section should be updated. 

# Action Items
|Action|Assignee|Deadline|Issues|
| --- | --- | --- | ---- | 
| Adding corresponding requirements to the use case diagram issues | Burak Yılmaz (tracker) | 13.04.2022 @17.00 | [#108](https://github.com/bounswe/bounswe2022group3/issues/108) | 
| Reviewing class diagram relations and correcting them | Kadir Ersoy | 11.04.2022 @20.00 | [#126](https://github.com/bounswe/bounswe2022group3/issues/126) | 
| Correcting class diagram according to the decided conventions | Mertcan Özkan (tracker) | 11.04.2022 @20.00 | ---- | 
| Correcting the use of `extends` and `includes` arrows in the use case diagram | Bengisu Takkin | 11.04.2022 @20.00 | [#121](https://github.com/bounswe/bounswe2022group3/issues/121) | 
| Changing the place of `createEvent` method | Nurlan Dadashov | 11.04.2022 @20.00 | ---- | 
| Adding `Feedback` section to the system requirements | Şule Erkul | 11.04.2022 @20.00 | [#73](https://github.com/bounswe/bounswe2022group3/issues/73#issuecomment-1094119269) | 
| Updating `Knowledge` section of the profile page requirements | Mertcan Özkan | 11.04.2022 @20.00 | ---- | 