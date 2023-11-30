# Usage in NodeJS
## requests Module
Set up your requests module...
```
npm i requests
```
```JS
// In your application
const requests = require('requests')
```
## Set up constants
Set the address for the FormbarJS instance you wish to connect to, and your API Key...
```JS
const FBJS_URL = 'http://172.16.3.159:420/';
const API_KEY = 'get ur own api key and put it here';
```
You can get your API key by logging into the instance of FormbarJS you wish to interact with and going to `/apikey`.
## Prepare header for API calls
```JS
let newReq =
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
requests(`${FBJS_URL}api/me`, newReq)
    .on('data', function (data) {
        console.log(data) // Log the data if the request comes back
    })
    .on('end', function (err) {
        // If there's a problem, handle it...
        if (err) return console.log('connection closed due to errors', err);
        console.log('end');
    });
```

# API

## Authentication
Requires api in header

## Permissions
Manager - 5<br>
Teacher - 4<br>
Mod - 3<br>
Student - 2<br>
Guest - 1<br>
Banned - 0

## Returnable Objects

### student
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

### poll
```
key: {
    "display": string,
    "responses": integer
    "color": hex string
}
```

### help
```
"reason": "a",
"time": {
	"hours": integer,
	"minutes": integer,
	"seconds": integer
}
```

## Endpoints

### Me
show user's data

#### Authentication
any permission level

#### URL
```GET /me```

#### Response
| Parameter        | Type           | Description |
| ---------------- | -------------- | ----------- |
| loggedIn         | boolean        | Indicates whether the user is currently logged in or not. A value of true means the user is logged in, while false means the user is not logged in. |
| id               | integer        | The unique identifier for the user. This could be used to reference the user in other parts of the system. |
| username         | string         | The username of the user. This is typically used for display purposes and may also be used for identification in some systems. |
| permissions      | integer        | The permissions level of the user. This could be used to control what actions the user is allowed to perform in the system. |
| classPermissions | integer        | The permissions level of the user within a specific class or course. This could be used to control what actions the user is allowed to perform within a specific class. |
| help             | help \| false | If there is no help ticket, the value of help will be false. If there is a help ticket, the value of help will be an object that represents the help ticket. The help object will contain detailed information about the help ticket, including the ticket's ID, subject, content, and other relevant details. For more information about the structure of the help object, see the [Help object documentation.](https://github.com/csmith1188/Formbar.js/wiki/HTTP-API#help) |
| break            | string \| boolean \| null | A string that provides break information for the user. This could be a reminder for the user to take a break. If the user does not need a break, this field will be null. |
| quizScore        | string \| null |             |
| pogMeter         | string \| null |             |


### Class
show class's data

#### Authentication
Requires API Key in header

#### URL
```GET /class/{classCode}```

#### Response
| Parameter     | Type    | Description                                                                          |
| ------------- | ------- | ------------------------------------------------------------------------------------ |
| className     | string  |                                                                                      |
| students      | object  | [refer to student object](https://github.com/csmith1188/Formbar.js/wiki/HTTP-API#student) |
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


### Current Class Students
show a class's logged-in students

#### Authentication
Requires API Key in header

#### URL
```GET /class/{classCode}/current-students```

#### Response
| Parameter | Type   | Description                      |
| --------- | ------ | -------------------------------- |
| students  | object | [refer to student object](https://github.com/csmith1188/Formbar.js/wiki/HTTP-API#student) |

### Class Students
show all a class's students

#### Authentication
Requires API Key in header

#### URL
```GET /class/{classCode}/all-students```

#### Response
| Parameter | Type   | Description                                                                          |
| --------- | ------ | ------------------------------------------------------------------------------------ |
| students  | object | [refer to student object](https://github.com/csmith1188/Formbar.js/wiki/HTTP-API#student) |


### Class Poll
show a class's polls

#### Authentication
Requires API Key in header

#### URL
```GET /class/{classCode}/poll```

#### Response
| Parameter     | Type         | Description                                                                    |
| ------------- | ------------ | ------------------------------------------------------------------------------ |
| totalStudents | integer      |                                                                                |
| pollPrompt    | string       |                                                                                |
| blindPoll     | boolean      |                                                                                |
| polls         | polls object | [refer to poll object](https://github.com/csmith1188/Formbar.js/wiki/HTTP-API#poll) |