
- Assuming that requests that contains `Auth: Bearer xxxx` in the header can be used to distinguish users

# Homepage

```jsx
//In the long term, these should be ranked according to recommendation, rating etc.
getCourses({'keyword': null || 'data science'}) -> [
  {
    'id':'634cdaead5643175d5196efc',
    'title': 'Introduction to Data Science',
    'rating': 4.7,
    'image': 'https://cdn.educba.com/academy/wp-content/uploads/2019/03/Introduction-To-Data-Science.jpg',
    'lecturer': {
      'id': '634cdce8f7505e71322a9663',
      'name' : 'Andkew MG',
    }
  },
  {
    'id':'634cdb493619c990775bac2f',
    'title': 'Data Science Fundamentals with Python',
    'rating': 4.2,
    'image': 'https://cdn.educba.com/academy/wp-content/uploads/2019/03/Introduction-To-Data-Science.jpg',
    'lecturer': {
      'id': '634cdce8f7505e71322a9663',
      'name' : 'Andkew MG',
    }
  },
]
```

```jsx
// Without auth token should return [] or 401
getEnrolledCourses() -> [
  {
    'id':'634cdaead5643175d5196efc',
    'title': 'Introduction to Data Science',
    'image': 'https://cdn.educba.com/academy/wp-content/uploads/2019/03/Introduction-To-Data-Science.jpg',
  },
  {
    'id':'634cdb493619c990775bac2f',
    'title': 'Data Science Fundamentals with Python',
    'image': 'https://cdn.educba.com/academy/wp-content/uploads/2019/03/Introduction-To-Data-Science.jpg',
  },
]
```

# Course Details

```jsx
getCourseDetail({'id':'634cdb493619c990775bac2f'}) -> {
  'id':'634cdb493619c990775bac2f',
  'title': 'Data Science Fundamentals with Python',
  'course_info':'Data Science is one of the hottest professions of the decade, and the demand for data scientists',
  'rating': 4.2,
  'lecturer': {
    'id': '634cdce8f7505e71322a9663',
    'name' : 'Andkew MG',
    'email': 'andkew.mg@boun.edu.tr', // for send email button
    'is_confirmed': true,
    'image': 'https://buacademy.com/static/image/634cdce8f7505e71322a9663'
  },
  'tags': ['data science', 'computer science', 'python'],
  'chapters': [
    {
      'id': '634cde32693cd0c82806e64c',
      'chapter_name': 'Introduction & Descriptive Statistics',
    },
    {
      'id': '634cde8a9dbd91c3a2c97324',
      'chapter_name': 'Data Visualization',
    },
    {
      'id': '634cde8fc2f25e1a7694d2f6',
      'chapter_name': 'Introduction to Probability Distributions',
    },
  ],
  'image': 'https://cdn.educba.com/academy/wp-content/uploads/2019/03/Introduction-To-Data-Science.jpg',
  'enrolled': true
}
```

```jsx
// with chapter id
getChapterContent({'id': '634cde8fc2f25e1a7694d2f6'}) -> {
  'id': '634cde8fc2f25e1a7694d2f6',
  'chapter_name': 'Introduction to Probability Distributions',
  'chapter_badge': {
    'id': '634cdf1fc580bb9493dd4490',
    'title': 'Master of Probabilties',
    'description': 'Easily calculates the probabilty of two people having the same birthday'
  },
  'content': [
    {
      'id': '634cdfe75160c8fddec65db5',
      'name': 'Random Numbers ',
      'body': 'mathematics and statistics, a random number is either Pseudo-random or a number generated for, or part of, a set exhibiting statistical randomness',
      'video': null || 'https://www.youtube.com/watch?v=dQw4w9WgXcQ',
      'discussion': {
        'id': '634ce35034f461e6d60bf0c0',
        'comments': []
      }
    },
    {
      'id': '634ce0e622649c2bce08c5b6',
      'name': 'Probability Distributions',
      'body': 'In probability theory and statistics, a probability distribution is the mathematical function that gives the probabilities of occurrence of different possible outcomes for an experiment.[1][2] It is a mathematical description of a random phenomenon in terms of its sample space and the probabilities of events (subsets of the sample space)',
      'video': null || 'https://www.youtube.com/watch?v=rTga41r3a4s',
      'discussion': {
        'id': '634ce1d9e9a76fa4ef1bcd8c',
        'comments': [
          {
            'user_id': '634ce2787e2bbeb5c6101002',
            'body': 'Hey! I could not understand how to prove the formula of T distrubition? Thanks',
            'date': '2022-10-17T05:07:07.309Z'
          },
          {
            'user_id': '634ce3163a433faaed739d2d',
            'body': 'Hi, you can check this video https://www.youtube.com/watch?v=jFOyzEJctUU',
            'date': '2022-10-17T05:07:07.309Z'
          }
        ]
      }
    }
  ]
}
```

# Login and Registration

```jsx
// POST
// EMAIL_SENT, USER_EXISTS, 
register({
  'email': 'muhammet.sen@boun.edu.tr',
  'name': 'Muhammet',
  'surname': 'Sen',
  'password': 'PassWord123',
}) -> 
{
  'result': 'EMAIL_SENT' // we can translate 'EMAIL_SENT' to 'Success! Please check your inbox to confirm your account.
}
```

```jsx
// POST
confirmEmail({
  'email': 'muhammet.sen@boun.edu.tr',
  'code': '749383'
}) -> 
{
  'id': '634cf129a727c14722a631fa',
  'email': 'muhammet.sen@boun.edu.tr',
  'accessToken':'UhuXWQvPLQW2qK93d0MaDJzGl8N',
  'refreshToken': '7yG2A55KWYw6LjAvCRwbNmw48bTw3O2CHO3K5fUHCk4Ad7ulCq'
}
```

```jsx
 
// POST
login({
  'email': 'muhammet.sen@boun.edu.tr',
  'password': 'PassWord123'
}) -> 
{
  'id': '634cf129a727c14722a631fa',
  'email': 'muhammet.sen@boun.edu.tr',
  'accessToken':'UhuXWQvPLQW2qK93d0MaDJzGl8N',
  'refreshToken': '7yG2A55KWYw6LjAvCRwbNmw48bTw3O2CHO3K5fUHCk4Ad7ulCq'
}
```

```jsx
// Could be the user's or other users' profiles
getUserProfile({'id': '634cf129a727c14722a631fa'}) -> {
  'id': '634cf129a727c14722a631fa',
  'name': 'Muhammet',
  'surname': 'Sen',
  'personal_info': {
    'bio': 'Hi! I am Muhammet. I am a junior computer engineering student. I have several projects and jobs going on. I am interested in backend development and DevOps',
    'badges': [
      {
        'id': '634cdf1fc580bb9493dd4490',
        'title': 'Master of Probabilties',
        'description': 'Easily calculates the probabilty of two people having the same birthday',
        'earned_at': '2022-10-17T08:02:07.309Z'
      },
    ],
    'interests': []
  },
  'is_private': true
}
```