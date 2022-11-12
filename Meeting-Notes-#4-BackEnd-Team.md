**Date**:  12.11.2022\
**Location**: Discord\
**Time**: 20:15 - 21:15\
**Note Taker**: Kadir Ersoy

**Participants**:
- Burak Yılmaz
- Mehmet Gökberk Arslan
- Kadir Ersoy
- Furkan Akkurt

# Agenda

- Backend naming conventions change
- Unit tests for all
- Enrollment, course
- Topic/Comment/Resource create, update endpoints
- Profile needs all fields implemented
- Research
    - Annotation
    - Geolocation
- Database population
- Development branch

# Discussion Notes

- Backend naming conventions change
    - Course→space - Furkan
    - Chapter→ Topic - Burak
    - Content→ resource - Burak
- Unit tests for all
- Create Topic/Comment/Resource should be
  - handled such that they will be connect to their upper objects `Space/Discussion/Topic`
- Profile needs all fields implemented
    - Knowledge= list of tags derived from contributed learning spaces
    - Interests= list of tags derived from joined spaces, content consumed/finished.
- Research
    - Annotation - Furkan
    - Geolocation - Kadir
    - We will introduce these research findings to the team at 13.11.2022 Sunday meeting 
- Database population
- Development branch
- Resource Endpoint API specs is ready. It should be implemented within next week.

# Action Items

|Action|Assignee|Deadline|Issue|
| --- | --- | --- | --- |
| Research Annotation | Furkan Akkurt | 13.11.2022 @20:00 |  |
| Research Geolocation | Kadir Ersoy | 13.11.2022 @20:00 |  |
| Update Naming conventions on backend | Burak yilmaz | 13.11.2022 @20:00 |  |
| Update profile endpoint implementation | Gokberk Arslan | 15.11.2022 @20:00 |  |
| Implement Unit tests | Backend Team | 18.11.2022 @12:00 |  |
| Open Development Branch | Backend Team | 18.11.2022 @12:00 |  |
| Create DB population script | Backend Team | 18.11.2022 @12:00 |  |
| Implementing Resource endpoint w.r.t [API specs](https://github.com/bounswe/bounswe2022group3/issues/352)| Backend Team | 18.11.2022 @12:00 |  |
