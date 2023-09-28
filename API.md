# Types

## student
```
username: {
    "loggedIn": boolean,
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
    "color": hex string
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
| Parameter     | Type    | Description                                                                          |
| ------------- | ------- | ------------------------------------------------------------------------------------ |
| className     | string  |                                                                                      |
| students      | object  | [refer to student object](https://github.com/csmith1188/Formbar.js/wiki/API#student) |
| pollStatus    | boolean |                                                                                      |
| posPollResObj | object  |                                                                                      |
| posTextRes    | boolean |                                                                                      |
| pollPrompt    | string  |                                                                                      |
| key           | string  |                                                                                      |
| lesson        | object  |                                                                                      |
| activeLesson  | boolean |                                                                                      |
| currentStep   | integer |                                                                                      |
| mode          | string  |                                                                                      |
| blindPoll     | boolean |                                                                                      |


## Current Class Students
show a class's logged-in students

### Authentication
Requires API Key in header

### URL
```GET /class/{classCode}/current-students```

### Response
| Parameter | Type   | Description                      |
| --------- | ------ | -------------------------------- |
| students  | object | [refer to student object](https://github.com/csmith1188/Formbar.js/wiki/API#student) |

## Class Students
show all a class's students

### Authentication
Requires API Key in header

### URL
```GET /class/{classCode}/all-students```

### Response
| Parameter | Type   | Description                                                                          |
| --------- | ------ | ------------------------------------------------------------------------------------ |
| students  | object | [refer to student object](https://github.com/csmith1188/Formbar.js/wiki/API#student) |


## Class Poll
show a class's polls

### Authentication
Requires API Key in header

### URL
```GET /class/{classCode}/poll```

### Response
| Parameter     | Type         | Description                                                                    |
| ------------- | ------------ | ------------------------------------------------------------------------------ |
| totalStudents | integer      |                                                                                |
| pollPrompt    | string       |                                                                                |
| blindPoll     | boolean      |                                                                                |
| polls         | polls object | [refer to poll object](https://github.com/csmith1188/Formbar.js/wiki/API#poll) |