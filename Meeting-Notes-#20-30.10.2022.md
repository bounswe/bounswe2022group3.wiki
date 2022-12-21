**Date**: 30.10.2022\
**Location**: Zoom\
**Time**: 20:00 - 22:00 \
**Note Taker**: Kadir Ersoy

**Participants**: 
- Burak Yılmaz
- Arif Akbaba
- Mehmet Gökberk Arslan
- Bilal Aytekin
- Nurlan Dadashov
- Hatice Şule Erkul
- Kadir Ersoy
- Salim Kemal Tirit
- Mertcan Özkan
- Muhammet Şen
- Furkan Akkurt
- Ali Berke Özdemir

# Agenda:
- A total review of statuses of Front and Mobile.
- Planning Milestone 1 report documenation.
- Planning Milestone 1 presentation.

# Discussion Notes
- Front and Mobile teams presented the current status of the project.
  - Both will update `Course` as `Learning Space`, `Enroll` as `Join`
  - Enrolling will be connected to backend for DEMO. We hope to do a run as a user sign's up and joins to a learning space.
  - Both Mobile and Front Course Detail pages needs notes and quizes on the bar.
  - Mobile Login and Profile missing. Will be done until Monday night.
    - Mobile Login page looks good. Needs Name and logo of our platform. Profile/Homepage bar underneath needs to be removed.
- We went over Milestone deliverables.
  - All deliverables will reviewed for updates on wording. 
    - Course  -> `Learning Space`
    - Chapter -> `Topic`
    - Content -> `Resource`
    - Enroll  -> `Join`
  - Requirements will be reviewed by @gokberk.
    - Please add these requirements to user actions 1.3.8.x
    - > Users shall be able to create topics and resources for their learning space and any other learning space as well.
    - > Users shall be able to delete topics and resources under their learning space.
    - > Users shall be able to delete topics and resources they created for any learning space.
  - Use Cases will be reviewed by @furkan.
  - Class Diagrams will be reviewed by @burak.
    - Topic and resource (chapter/content) needs owner_id
    - Discussion needs resource_id field. For the resource comments.
    - Comment needs discussion_id field.
  - Scenarios will be reviewed by @kadir.
    - Acceptance criterias needs to be updated.
- Indiviual reports should be documented [here](https://github.com/bounswe/bounswe2022group3/wiki/individual-reports-451)
  - Be careful about issue links in individual reports. #xxx is not enough for issue link.
- Milestone presentation will be done by Salim and Nurlan.
  - Live demo. We have a scenario about:
    - User logging in, 
    - Browsing home page, looking for learning spaces
    - Finds a space, gets in to space detail, joins,
    - Back to homepage, sees the new space in my spaces
  - Talking about what has achieved until milestone 1 and what will be done for the next milestone.

# Action Items
| Action | Assignee | Deadline | Issue |
| --- | --- | --- | --- |
| Review Requirements | Gokberk Arslan | 31.10.2022 | [#330](https://github.com/bounswe/bounswe2022group3/issues/330) |
| Review Use cases | Furkan Akkurt | 31.10.2022 | [#329](https://github.com/bounswe/bounswe2022group3/issues/329) |
| Review Class Diagrams | Burak Yilmaz | 31.10.2022 | |
| Review Scenarios | Kadir Ersoy | 31.10.2022 | |
| Get ready/practice for presentation | Nurlan, Salim | 31.10.2022 | |

