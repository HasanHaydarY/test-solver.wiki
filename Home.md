Here’s a detailed structure for your wiki with the requested sections and example requests/responses:

## 1. Introduction
The Test Solver project is designed to allow students to participate in tests, track their test performance, and manage test data. This wiki will guide you through using the API, including creating students, tests, and tracking student test participation.

The application uses Spring Boot with RESTful services, an H2 in-memory database for testing purposes, and includes unit and integration tests. This documentation provides examples of how to interact with the available endpoints.

## 2. API Flow
The typical usage flow of the system involves:

1. Creating a Student: Register a student who will participate in tests.
1. Creating a Test: Administer a test, which includes exactly 10 questions.
1. Tracking Participation: Once a student participates in a test, their performance is recorded and can be retrieved for review.

## 3. Student Creation

Sample Request:

`POST /students
Content-Type: application/json

{
  "firstName": "John",
  "lastName": "Doe",
  "studentNumber": "123456"
}`

Response:

`{
  "id": 1,
  "firstName": "John",
  "lastName": "Doe",
  "studentNumber": "123456"
}`

This endpoint registers a new student with the provided details.

## 4. Test Creation

Sample Request:

`POST /tests
Content-Type: application/json

{
  "testName": "Mathematics Test",
  "questionDTOList": [
    {
      "question": "Does 2+2 equal 4?",
      "answer": true
    },
    {
      "question": "Is the Earth round?",
      "answer": true
    },
    {
      "question": "Is fire cold?",
      "answer": false
    },
    {
      "question": "Does water freeze at 0°C?",
      "answer": true
    },
    {
      "question": "Is Python a snake?",
      "answer": true
    },
    {
      "question": "Is JavaScript a programming language?",
      "answer": true
    },
    {
      "question": "Is 5 greater than 10?",
      "answer": false
    },
    {
      "question": "Can humans breathe underwater?",
      "answer": false
    },
    {
      "question": "Is the sun a star?",
      "answer": true
    },
    {
      "question": "Is the capital of France Berlin?",
      "answer": false
    }
  ]
}
`

Response:

`{
  "id": 1,
  "testName": "Mathematics Test",
  "questions": [
    {
      "id": 1,
      "question": "Does 2+2 equal 4?",
      "answer": true
    },
    {
      "id": 2,
      "question": "Is the Earth round?",
      "answer": true
    },
    .....
  ]
}
`

## 5. Student Test Participation

Sample Request:

`POST /studentTestParticipation
Content-Type: application/json

{
  "studentId": 1,
  "testId": 1,
  "answerList": [true, false, true, true, false, true, true, false, true, true]
}`

Response:

`{
  "id": 1,
  "studentId": 1,
  "testId": 1,
  "score": 80,
  "isActive": false,
  "answerList": [true, false, true, true, false, true, true, false, true, true]
}
`

The isActive field will be set to false if exactly 10 answers are provided in the answerList. If fewer than 10 answers are submitted, isActive will be true.
The response includes the id, studentId, testId, score, isActive, and the answerList to provide complete participation details.





