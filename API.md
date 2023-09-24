# types

## students
```
username: {
    "username": string,
    "id": integer,
    "permissions": integer,
    "help": string,
    "break": string,
    "quizScore": string
}
```

## poll
```
key: {
    "display": string,
    "responses": integer
}
```

# API

## Me
show user's data

### Authentication
Requires API Key in header

### URL
```GET /me```

### Response
| Parameter   | Type           | Description |
| ----------- | -------------- | ----------- |
| loggedIn    | boolean        |             |
| username    | string         |             |
| id          | integer        |             |
| permissions | integer        |             |
| help        | string \| null |             |
| break       | string \| null |             |
| quizScore   | string \| null |             |


## Class
show class's data

### Authentication
Requires API Key in header

### URL
```GET /class/{classCode}```

### Response
| Parameter     | Type    | Description                      |
| ------------- | ------- | -------------------------------- |
| className     | string  |                                  |
| students      | object  | a list of all logged-in students |
| pollStatus    | boolean |                                  |
| posPollResObj | object  |                                  |
| posTextRes    | boolean |                                  |
| pollPrompt    | string  |                                  |
| key           | string  |                                  |
| lesson        | object  |                                  |
| activeLesson  | boolean |                                  |
| currentStep   | integer |                                  |
| mode          | string  |                                  |
| blindPoll     | boolean |                                  |


## Current Class Students
show a class's logged-in students

### Authentication
Requires API Key in header

### URL
```GET /class/{classCode}/current-students```

### Response
| Parameter | Type   | Description                      |
| --------- | ------ | -------------------------------- |
| students  | object | a list of all logged-in students |

## Class Students
show all a class's students

### Authentication
Requires API Key in header

### URL
```GET /class/{classCode}/all-students```

### Response
| Parameter | Type   | Description            |
| --------- | ------ | ---------------------- |
| students  | object | a list of all students |


## Class Poll
show a class's polls

### Authentication
Requires API Key in header

### URL
```GET /class/{classCode}/poll```

### Response
| Parameter     | Type         | Description                   |
| ------------- | ------------ | ----------------------------- |
| totalStudents | integer      |                               |
| pollPrompt    | string       |                               |
| polls         | polls object | polls object referenced above |