# Usage in Python

## Install requests module
```py
pip install requests
```

## Set up constants
```py
FBJS_URL = 'http://172.16.3.100:420/api'
API_KEY = 'get your own api key and put it here'
```

You can get your API key by logging into the instance of FormbarJS you wish to interact with and going to `/profile`.
## Prepare header for API calls
```py
headers = {
    'API': API_KEY,
    'Content-Type': 'application/json'
}
```

## Make the GET request
```py
import requests

try:
    response = requests.get(f'{FBJS_URL}/me', headers=headers)
    response.raise_for_status()
    data = response.json()
    print(data)
except requests.exceptions.RequestException as err:
    print('Connection closed due to errors:', err)
```

# Usage in NodeJS
## Set up constants
Set the address for the FormbarJS instance you wish to connect to, and your API Key...
```JS
const FBJS_URL = 'http://172.16.3.100:420/api';
const API_KEY = 'get ur own api key and put it here';
```
You can get your API key by logging into the instance of FormbarJS you wish to interact with and going to `/profile`.
## Prepare header for API calls
```JS
let reqOptions =
{
   method: 'GET',
   headers: {
      'API': API_KEY,
      'Content-Type': 'application/json'
   }
};
```
## Make the GET request
```JS
fetch(`${FBJS_URL}/me`, reqOptions)
   .then((response) => {
      // Convert received data to JSON
      return response.json();
   })
   .then((data) => {
      // Log the data if the request is successful
      console.log(data);
   })
   .catch((err) => {
      // If there's a problem, handle it...
      if (err) console.log('connection closed due to errors', err);
   });
```

# Overview

## Authentication
Each request must include an `API` header with a valid API key. You can get your API key by logging into the instance of FormbarJS you wish to interact with and going to `/profile`.

## Permissions
Permissions are hierarchical (higher number includes all capabilities of lower numbers):

| Role    | Level |
|---------|-------|
| Manager | 5     |
| Teacher | 4     |
| Mod     | 3     |
| Student | 2     |
| Guest   | 1     |
| Banned  | 0     |

## Returnable Objects

### Student
```JS
Username: {
   "loggedIn": Boolean,
   "username": String,
   "id": Integer,
   "permissions": Integer,
   "help": String,
   "break": String,
   "quizScore": String
}
```

### Poll
```JS
"poll": {
   "status": Boolean,
   "responses": Object, // Object of Poll Responses
   "textRes": Boolean,
   "prompt": String,
   "weight": Integer,
   "blind": Boolean
}
```

### Poll Response
```JS
// key is the same as the answer
Key: {
   "answer": String,
   "weight": Float.
   "color": HexString.
   "responses": Integer
}
```

### Help
```JS
"reason": String,
"time": {
   "hours": Integer,
   "minutes": Integer,
   "seconds": Integer
}
```

## Endpoints

| Method | Path                                             | Permission Level     | Description                                                  |
|--------|--------------------------------------------------|----------------------|--------------------------------------------------------------|
| GET    | /api/me                                          | Any (API or session) | Provides user's data based on API key/session.              |
| GET    | /api/class/{classId}                             | Student in class     | Class snapshot (students, poll, settings).                  |
| GET    | /api/class/{classId}/students                    | Manage class         | Students of class (includes guests if present).             |
| GET    | /api/class/{classId}/polls                       | Student in class     | Current poll status and aggregated responses.               |
| GET    | /api/class/{classId}/permissions                 | Student in class     | Class permission thresholds.                                |
| GET    | /api/class/{classId}/active                      | Manage class         | Whether the class is currently active.                      |
| GET    | /api/class/{classId}/banned                      | Manage students      | List of banned users in the class.                          |
| GET    | /api/class/{classId}/help/request                | Student in class     | Create a help ticket for the requester.                     |
| GET    | /api/class/{classId}/students/{userId}/help/delete | Control polls      | Delete a student's help ticket.                             |
| GET    | /api/class/{classId}/students/{userId}/break/approve | Break & Help      | Approve a student's break request.                          |
| POST   | /api/class/{classId}/students/{userId}/break/deny | Break & Help        | Deny a student's break request.                             |
| POST   | /api/class/{classId}/break/request               | Student in class     | Request a break in the current class.                       |
| POST   | /api/class/{classId}/break/end                   | Student in class     | End the current user's break.                               |
| POST   | /api/class/{classId}/start                       | Manage class         | Start the class session.                                    |
| POST   | /api/class/{classId}/end                         | Manage class         | End the class session.                                      |
| POST   | /api/class/{classId}/join                        | Guest                | Join the current class session.                             |
| POST   | /api/class/{classId}/leave                       | Guest                | Leave the current class session (remain in classroom).      |
| POST   | /api/room/{code}/join                            | Guest                | Join a classroom by invite/code.                            |
| POST   | /api/class/{classId}/leave                       | Guest                | Leave the classroom entirely (room leave).                  |
| GET    | /api/room/{id}/links                             | Member of class      | Get class links.                                            |
| POST   | /api/room/{id}/links/add                         | Teacher              | Add a class link.                                           |
| POST   | /api/room/{id}/links/change                      | Teacher              | Update a class link.                                        |
| POST   | /api/room/{id}/links/remove                      | Teacher              | Remove a class link.                                        |
| GET    | /api/room/tags                                   | Member of class      | Get class tags.                                             |
| POST   | /api/room/tags                                   | Teacher              | Set class tags.                                             |
| POST   | /api/class/{classId}/polls/create                | Control polls        | Create/start a poll (legacy or object body supported).      |
| POST   | /api/class/{classId}/polls/end                   | Control polls        | End the current poll.                                       |
| POST   | /api/class/{classId}/polls/clear                 | Control polls        | Clear the current poll (no save).                           |
| POST   | /api/class/{classId}/polls/response              | Student in class     | Submit a poll response.                                     |
| POST   | /api/digipogs/award                              | Manage class         | Award digipogs to a user.                                   |
| POST   | /api/digipogs/transfer                           | Student              | Transfer digipogs between users (PIN required).             |
| GET    | /api/user/{id}                                   | Any                  | Public user info; includes email for self/manager.          |
| GET    | /api/user/{id}/ownedClasses                      | Teacher/self/manager | List classes owned by the user.                             |
| GET    | /api/user/{id}/class                             | Self/manager         | The user's active class (id, name) if any.                  |
| GET    | /api/apiPermissionCheck                          | Logged-in in class   | Check if API key user has a specific class capability.      |

## Endpoint Information
This includes information regarding both endpoint responses and parameters.

## GET /me

### Response

| Parameter        | Type                      | Permissions | Description |
|------------------|---------------------------|-------------|-------------|
| loggedIn         | Boolean                   | Any         | Whether the user is currently logged in. |
| id               | Integer                   | Any         | The user’s unique identifier. |
| email            | String                    | Any         | The user’s email address. |
| permissions      | Integer                   | Any         | The user’s global permission level. |
| classPermissions | Integer                   | Any         | The user’s permission level within a class. |
| help             | Object \| False \| Null   | Any         | `null` if no help ticket exists; otherwise an object representing the user’s help ticket. See [help object](https://github.com/csmith1188/Formbar.js/wiki/HTTP-API#help). |
| break            | String \| Boolean \| Null | Any         | `null` if logged out, `false` if not on break, `true` if on break, or a string describing a pending break request. |
| quizScore        | String \| Null            | Any         | User’s quiz score in the format `"score/total"`, or `null`/empty if not applicable. |
| pogMeter         | Integer \| Null           | Any         | User’s current pog meter progress, or `null` if not logged in. |

---

## GET /class/{classId}

### Response

| Parameter    | Type    | Permissions | Description |
|--------------|---------|-------------|-------------|
| id           | Integer | Student     | The class’s unique identifier. |
| className    | String  | Student     | The name of the class. |
| students     | Object  | Mixed       | Object containing all students in the class. Each key is a username; each value is a [student object](https://github.com/csmith1188/Formbar.js/wiki/HTTP-API#student).<br><br>**Permission details:**<ul><li>`loggedIn`, `id`, `username`: Student</li><li>`permissions`, `classPermissions`, `help`, `break`, `quizScore`, `pogMeter`: Mod or Teacher (teachers see full details)</li></ul> |
| poll         | Object  | Student     | The current [poll object](https://github.com/csmith1188/Formbar.js/wiki/HTTP-API#poll). |
| key          | String  | Student     | Class access key. |
| lesson       | Object  | Student     | The current lesson object. |
| activeLesson | Boolean | Student     | Whether there’s an active lesson. |
| currentStep  | Integer | Student     | The current lesson step. |
| quiz         | Boolean | Student     | Whether there’s an active quiz. |
| mode         | String  | Student     | The current mode (e.g., `poll`, `quiz`, `lesson`, `game`). |

---

## GET /class/{classId}/students

### Response

| Parameter | Type   | Permissions | Description |
|-----------|--------|-------------|-------------|
| students  | Object | Mixed       | Object of all students in the class. See [student object](https://github.com/csmith1188/Formbar.js/wiki/HTTP-API#student).<br><br>**Permission details:**<ul><li>`loggedIn`, `id`, `username`: Student</li><li>`permissions`, `classPermissions`, `help`, `break`, `quizScore`, `pogMeter`: Mod or Teacher (teachers see full details)</li></ul> |

---

## GET /class/{classId}/polls

### Response

| Parameter     | Type    | Permissions | Description |
|---------------|---------|-------------|-------------|
| status        | Boolean | Any         | Whether a poll is currently active. |
| totalStudents | Integer | Any         | Total number of students in the class. |
| responses     | Object  | Any         | Poll responses by option. See [poll response object](https://github.com/csmith1188/Formbar.js/wiki/HTTP-API#poll-response). |
| textRes       | String  | Any         | The current poll question. |
| prompt        | String  | Any         | The poll’s display text or question prompt. |
| weight        | Boolean | Any         | Indicates the poll’s contribution weight to the quiz or pog meter. |
| blind         | Boolean | Any         | Whether the poll is blind (students can’t see others’ responses). |

---

# API Reference

---

## GET /apiPermissionCheck

### Parameters

| Parameter      | Type   | Permissions | Description |
|----------------|--------|-------------|-------------|
| api            | String | Any         | The API route or endpoint being checked. |
| permissionType | String | Any         | The permission type to verify against the current user or class context. |

### Response

| Parameter | Type   | Permissions | Description |
|------------|--------|-------------|-------------|
| allowed    | Object | Any         | Returns `{ allowed: true }` if permitted, otherwise `{ reason: "..." }`. |

### Errors

| Status | Description |
|--------|-------------|
| 400    | Invalid or missing parameters. |
| 403    | Permission denied. |
| 500    | Internal server error. |

---

## GET /api/class/{id}/permissions

### Path Parameters

| Parameter | Type   | Permissions | Description |
|-----------|--------|-------------|-------------|
| id        | Number | Logged In   | The unique class ID. Must be a member of the class. |

### Response

| Parameter   | Type   | Permissions | Description |
|--------------|--------|-------------|-------------|
| thresholds   | Object | Teacher / Mod | Permission thresholds for the class. |

### Errors

| Status | Description |
|--------|-------------|
| 403    | User is not in the class. |
| 404    | Class not active. |

---

## GET /api/class/{id}/active

### Path Parameters

| Parameter | Type   | Permissions | Description |
|-----------|--------|-------------|-------------|
| id        | Number | Logged In   | The class ID. Must be a member of the class. |

### Response

| Parameter | Type    | Permissions | Description |
|-----------|---------|-------------|-------------|
| isActive  | Boolean | Any         | Whether the class is currently active. |

### Errors

| Status | Description |
|--------|-------------|
| 403    | Not a member of the classroom. |
| 500    | Server error. |

---

## GET /api/class/{id}/banned

### Path Parameters

| Parameter | Type   | Permissions | Description |
|-----------|--------|-------------|-------------|
| id        | Number | Teacher / Mod | The class ID. |

### Response

| Parameter   | Type    | Permissions | Description |
|--------------|---------|-------------|-------------|
| id           | Number  | Teacher / Mod | Banned user ID. |
| email        | String  | Teacher / Mod | User email. |
| displayName  | String  | Teacher / Mod | Display name of the user. |

### Errors

| Status | Description |
|--------|-------------|
| 404    | Class not started. |
| 500    | Server error. |

---

## GET /api/class/{id}/help/request

### Path Parameters

| Parameter | Type   | Permissions | Description |
|-----------|--------|-------------|-------------|
| id        | Number | Logged In   | Class ID. |

### Response

| Parameter | Type   | Permissions | Description |
|-----------|--------|-------------|-------------|
| message   | String | Any         | Returns a success message. |

### Errors

| Status | Description |
|--------|-------------|
| 403    | Not in class. |
| 500    | `{ error: string }`. |

---

## GET /api/class/{id}/students/{userId}/help/delete

### Path Parameters

| Parameter | Type   | Permissions | Description |
|-----------|--------|-------------|-------------|
| id        | Number | Teacher / Mod | Class ID. |
| userId    | Number | Teacher / Mod | Student ID. |

### Authentication

Class permission: `controlPolls`

### Response

| Parameter | Type   | Permissions | Description |
|-----------|--------|-------------|-------------|
| message   | String | Any         | Success message. |

### Errors

| Status | Description |
|--------|-------------|
| 500    | `{ error: string }`. |

---

## GET /api/class/{id}/students/{userId}/break/approve

### Path Parameters

| Parameter | Type   | Permissions | Description |
|-----------|--------|-------------|-------------|
| id        | Number | Teacher / Mod | Class ID. |
| userId    | Number | Teacher / Mod | Student ID. |

### Response

| Parameter | Type   | Permissions | Description |
|-----------|--------|-------------|-------------|
| message   | String | Any         | Success message. |

### Errors

| Status | Description |
|--------|-------------|
| 403    | Not permitted. |
| 500    | `{ error: string }`. |

---

## POST /api/class/{id}/students/{userId}/break/deny

### Path Parameters

| Parameter | Type   | Permissions | Description |
|-----------|--------|-------------|-------------|
| id        | Number | Teacher / Mod | Class ID. |
| userId    | Number | Teacher / Mod | Student ID. |

### Response

| Parameter | Type   | Permissions | Description |
|-----------|--------|-------------|-------------|
| message   | String | Any         | Success message. |

### Errors

| Status | Description |
|--------|-------------|
| 403    | Not permitted. |
| 500    | `{ error: string }`. |

---

## POST /api/class/{id}/break/request

### Path Parameters

| Parameter | Type   | Permissions | Description |
|-----------|--------|-------------|-------------|
| id        | Number | Logged In | Class ID. |

### Body

| Parameter | Type   | Required | Description |
|-----------|--------|----------|-------------|
| reason    | String | Yes      | Text reason for the break. |

### Response

| Parameter | Type   | Permissions | Description |
|-----------|--------|-------------|-------------|
| message   | String | Any         | Success message. |

### Errors

| Status | Description |
|--------|-------------|
| 400    | `{ error: 'A reason for the break must be provided.' }` |
| 403/500| Authorization or server error. |

---

## POST /api/class/{id}/break/end

### Path Parameters

| Parameter | Type   | Permissions | Description |
|-----------|--------|-------------|-------------|
| id        | Number | Logged In | Class ID. |

### Response

| Parameter | Type   | Permissions | Description |
|-----------|--------|-------------|-------------|
| message   | String | Any         | Success message. |

### Errors

| Status | Description |
|--------|-------------|
| 403    | Authorization error. |
| 500    | Server error. |

---

## POST /api/class/{id}/start

### Path Parameters

| Parameter | Type   | Permissions | Description |
|-----------|--------|-------------|-------------|
| id        | Number | Teacher | Class ID. |

### Authentication

Class permission: `manageClass`

### Response

| Parameter | Type   | Permissions | Description |
|-----------|--------|-------------|-------------|
| message   | String | Any         | Success message. |

### Errors

| Status | Description |
|--------|-------------|
| 500    | Server error. |

---

## POST /api/class/{id}/end

### Path Parameters

| Parameter | Type   | Permissions | Description |
|-----------|--------|-------------|-------------|
| id        | Number | Teacher | Class ID. |

### Authentication

Class permission: `manageClass`

### Response

| Parameter | Type   | Permissions | Description |
|-----------|--------|-------------|-------------|
| message   | String | Any         | Success message. |

### Errors

| Status | Description |
|--------|-------------|
| 500    | Server error. |

---

## POST /api/class/{id}/join

### Path Parameters

| Parameter | Type   | Permissions | Description |
|-----------|--------|-------------|-------------|
| id        | Number | Logged In | Class ID. |

### Response

| Parameter | Type   | Permissions | Description |
|-----------|--------|-------------|-------------|
| message   | String | Any         | `{ message: 'Success' }` |

### Errors

| Status | Description |
|--------|-------------|
| 500    | `{ error: string }`. |

---

## POST /api/class/{id}/leave (session)

### Path Parameters

| Parameter | Type   | Permissions | Description |
|-----------|--------|-------------|-------------|
| id        | Number | Logged In | Class ID. |

### Response

| Parameter | Type   | Permissions | Description |
|-----------|--------|-------------|-------------|
| message   | String | Any         | `{ message: 'Success' }` |

### Errors

| Status | Description |
|--------|-------------|
| 403    | Unauthorized. |
| 500    | `{ error: string }`. |

---

## POST /api/room/{code}/join

### Path Parameters

| Parameter | Type   | Permissions | Description |
|-----------|--------|-------------|-------------|
| code      | String | Any         | Room code to join. |

### Response

| Parameter | Type   | Permissions | Description |
|-----------|--------|-------------|-------------|
| message   | String | Any         | `{ message: 'Success' }` |

### Errors

| Status | Description |
|--------|-------------|
| 500    | `{ error: string }`. |

---

## POST /api/class/{id}/leave (room)

### Path Parameters

| Parameter | Type   | Permissions | Description |
|-----------|--------|-------------|-------------|
| id        | Number | Logged In | Class ID. |

### Response

| Parameter | Type   | Permissions | Description |
|-----------|--------|-------------|-------------|
| message   | String | Any         | `{ message: 'Success' }` |

### Errors

| Status | Description |
|--------|-------------|
| 500    | `{ error: string }`. |

---

## GET /api/room/{id}/links

### Path Parameters

| Parameter | Type   | Permissions | Description |
|-----------|--------|-------------|-------------|
| id        | Number | Member | The class ID. |

### Response

| Parameter | Type   | Permissions | Description |
|-----------|--------|-------------|-------------|
| links     | Array  | Member | Array of `{ name: string, url: string }`. |

### Errors

| Status | Description |
|--------|-------------|
| 500    | `{ error: string }`. |

---

## POST /api/room/{id}/links/add

### Path Parameters

| Parameter | Type   | Permissions | Description |
|-----------|--------|-------------|-------------|
| id        | Number | Teacher | The class ID. |

### Body

| Parameter | Type   | Required | Description |
|-----------|--------|----------|-------------|
| name      | String | Yes | Link display name. |
| url       | String | Yes | URL to add. |

### Response

| Parameter | Type   | Permissions | Description |
|-----------|--------|-------------|-------------|
| message   | String | Teacher | `'Link added successfully.'` |

### Errors

| Status | Description |
|--------|-------------|
| 400    | `{ error: 'Name and URL are required.' }` |
| 500    | Server error. |

---

## POST /api/room/{id}/links/change

### Path Parameters

| Parameter | Type   | Permissions | Description |
|-----------|--------|-------------|-------------|
| id        | Number | Teacher | Class ID. |

### Body

| Parameter | Type   | Required | Description |
|-----------|--------|----------|-------------|
| name      | String | Yes | New name for the link. |
| url       | String | Yes | Updated link URL. |
| oldName   | String | Optional | Previous link name to replace. |

### Response

| Parameter | Type   | Permissions | Description |
|-----------|--------|-------------|-------------|
| message   | String | Teacher | `'Link updated successfully.'` |

### Errors

| Status | Description |
|--------|-------------|
| 400    | `{ error: 'Name and URL are required.' }` |
| 500    | Server error. |

---

## POST /api/room/{id}/links/remove

### Path Parameters

| Parameter | Type   | Permissions | Description |
|-----------|--------|-------------|-------------|
| id        | Number | Teacher | Class ID. |

### Body

| Parameter | Type   | Required | Description |
|-----------|--------|----------|-------------|
| name      | String | Yes | Link name to remove. |

### Response

| Parameter | Type   | Permissions | Description |
|-----------|--------|-------------|-------------|
| message   | String | Teacher | `'Link removed successfully.'` |

### Errors

| Status | Description |
|--------|-------------|
| 400    | `{ error: 'Name is required.' }` |
| 500    | Server error. |

---

## GET /api/room/tags

### Response

| Parameter | Type    | Permissions | Description |
|-----------|---------|-------------|-------------|
| tags      | String[]| Any | Array of class tags. |

### Errors

| Status | Description |
|--------|-------------|
| 404    | `{ error: 'Class not found or not loaded.' }` |
| 500    | Server error. |

---

## POST /api/room/tags

### Body

| Parameter | Type   | Required | Description |
|-----------|--------|----------|-------------|
| tags      | String[] | Yes | Array of tags to assign. |

### Response

| Parameter | Type   | Permissions | Description |
|-----------|--------|-------------|-------------|
| message   | String | Any | `'Success'`. |

### Errors

| Status | Description |
|--------|-------------|
| 400    | `{ error: 'tags must be an array of strings' }` |
| 404/500| Not found or server error. |

---

## POST /api/class/{id}/polls/create

### Path Parameters

| Parameter | Type   | Permissions | Description |
|-----------|--------|-------------|-------------|
| id        | Number | Teacher / Mod | Class ID. |

### Body

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| prompt | String | Yes | Poll question or prompt. |
| answers | Array | Yes | Array of `{ answer, weight, color }` objects. |
| blind | Boolean | Optional | Whether the poll hides others' responses. |
| weight | Number | Optional | Poll weight for scoring. |
| tags | String[] | Optional | Associated tags. |
| studentsAllowedToVote | String[] | Optional | Restrict who can vote. |
| allowTextResponses | Boolean | Optional | Enables free-text responses. |
| allowMultipleResponses | Boolean | Optional | Allow selecting multiple answers. |

### Response

| Parameter | Type   | Permissions | Description |
|-----------|--------|-------------|-------------|
| message   | String | Teacher / Mod | `'Success'`. |

### Errors

| Status | Description |
|--------|-------------|
| 500    | `{ error: string }`. |

---

## POST /api/class/{id}/polls/end

### Path Parameters

| Parameter | Type   | Permissions | Description |
|-----------|--------|-------------|-------------|
| id        | Number | Teacher / Mod | Class ID. |

### Response

| Parameter | Type   | Permissions | Description |
|-----------|--------|-------------|-------------|
| message   | String | Any | `'Success'`. |

### Errors

| Status | Description |
|--------|-------------|
| 500    | `{ error: string }`. |

---

## POST /api/class/{id}/polls/clear

### Path Parameters

| Parameter | Type   | Permissions | Description |
|-----------|--------|-------------|-------------|
| id        | Number | Teacher / Mod | Class ID. |

### Response

| Parameter | Type   | Permissions | Description |
|-----------|--------|-------------|-------------|
| message   | String | Any | `'Success'`. |

### Errors

| Status | Description |
|--------|-------------|
| 500    | `{ error: string }`. |

---

## POST /api/class/{id}/polls/response

### Path Parameters

| Parameter | Type   | Permissions | Description |
|-----------|--------|-------------|-------------|
| id        | Number | Logged In | Class ID. |

### Body

| Parameter | Type   | Required | Description |
|-----------|--------|----------|-------------|
| response  | String | Yes | Chosen response option. |
| textRes   | String | Optional | Additional text response if enabled. |

### Response

| Parameter | Type   | Permissions | Description |
|-----------|--------|-------------|-------------|
| message   | String | Any | `'Success'`. |

### Errors

| Status | Description |
|--------|-------------|
| 500    | `{ error: string }`. |

---

## POST /api/digipogs/award

### Body

| Parameter | Type   | Required | Description |
|-----------|--------|----------|-------------|
| from      | Number | Yes | Awarder user ID. |
| to        | Number | Yes | Recipient user ID. |
| amount    | Number | Yes | Amount of digipogs. |

### Response

| Parameter | Type   | Permissions | Description |
|-----------|--------|-------------|-------------|
| success   | Boolean| Manager / Teacher | Indicates success. |
| message   | String | Any | Message response. |

### Errors

| Status | Description |
|--------|-------------|
| 400    | `{ success: false, message: string }`. |
| 500    | `{ error: string }`. |

---

## POST /api/digipogs/transfer

### Body

| Parameter | Type   | Required | Description |
|-----------|--------|----------|-------------|
| from      | Number | Yes | Sender ID. |
| to        | Number | Yes | Receiver ID. |
| amount    | Number | Yes | Amount of digipogs. |
| pin       | String | Yes | Transfer verification PIN. |
| reason    | String | Optional | Transfer reason. |

### Response

| Parameter | Type   | Permissions | Description |
|-----------|--------|-------------|-------------|
| success   | Boolean| Any | Whether transfer succeeded. |
| message   | String | Any | Response message. |

### Errors

| Status | Description |
|--------|-------------|
| 400    | `{ success: false, message: string }`. |
| 500    | `{ error: string }`. |

---

## GET /api/user/{id}

### Path Parameters

| Parameter | Type   | Permissions | Description |
|-----------|--------|-------------|-------------|
| id        | Number | Any         | User ID. |

### Response

| Parameter     | Type     | Permissions     | Description |
|----------------|----------|-----------------|-------------|
| id             | Number   | Any             | The user’s unique identifier. |
| email          | String   | Teacher/Manager | The user’s email address. Hidden from students and other users without permission. |
| permissions    | Number   | Any             | The user’s global permission level. |
| digipogs       | Number   | Any             | The total number of digipogs the user currently holds. |
| displayName    | String   | Any             | The user’s chosen display name. |
| verified       | Boolean  | Any             | Whether the user’s account has been verified. |

### Errors

| Status | Description |
|--------|-------------|
| 404    | `{ error: 'User not found.' }` |
| 500    | `{ error: string }` |