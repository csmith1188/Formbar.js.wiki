**Note:** Before doing this, you either need your own Formbar server running, or you need a public instance of Formbar that you can use.

# Overview
This page details how external apps can interact with Formbar through the WebSocket API. This allows many actions such as reading polls and class information live as updates come through.

# Usage in NodeJS

## Add socket.io-client library
```bash
npm i socket.io-client
```
```JS
const { io } = require('socket.io-client');
```

## Set up Formbar URL and API key
Set the IP address for the FormbarJS instance you wish to connect to, along with your API key
```JS
const FORMBAR_URL = 'http://172.16.3.159:420/'; // Example ip
const API_KEY = 'get ur own api key and put it here';
```
You can get your API key by logging into the instance of FormbarJS you wish to interact with and going to `/apikey`.

## Prepare socket for API calls
Set the Formbar URL and API key with this. This will attempt to connect to Formbar and authenticate with the API key provided.
```JS
const socket = io(FORMBAR_URL, {
    extraHeaders: {
        api: API_KEY
    }
});
```

## Connect to the Formbar
To detect when you're connected, listen to the 'connect' event. From here, you can begin emitting and listening to various events.
When connected, a `setClass` event will automatically be emitted. If you wish to manually get your active class in the future, then emit a `getActiveClass` event.
```JS
socket.on('connect', () => {
    console.log('Connected');
});

socket.on('setClass', (newClassId) => {
    console.log(`The user is currently in the class with id ${newClassId}`);
});
```

## Making a request
Firstly, we're going to emit an event to join a class session. This requires the user to be in the classroom before making the request. To join a classroom for the first time, you would use the `joinRoom` event with a class code instead.<br>
NOTE: The `joinClass` or `joinRoom` socket events will not work on teacher accounts.
```JS
let classId = 1; // Class Id here
let classCode = 'vmnt' // If you're not already in the classroom, you can join it by using the class code.
socket.emit('joinClass', classId);
socket.on('joinClass', (response) => {
    // If joining the class is successful, it will return true.
    if (response == true) {
        console.log('Successfully joined class')
        socket.emit('classUpdate')
    } else {
        // If not, try to join the classroom with the class code.
        socket.emit('joinRoom', classCode);
        console.log('Failed to join class: ' + response)
    }
});
```

After requesting data by emitting `classUpdate`, you can listen for the data like this. This is the same way the `joinClass` event works above.<br>
The code below will log the classroom data.
```JS
socket.on('classUpdate', (classroomData) => {
    console.log(classroomData);
});
```

## Sending poll responses

This is how you can send a poll response when there's an active poll in the classroom. Below shows answering a true or false poll. If there's a text option in the poll, then you can use a third argument in order to send a text response.
```JS
// True or false 
socket.emit('pollResp', 'True')

// Text response
socket.emit('pollResp', '', 'Text response here')
```

This will check if there is a connection error and attempt to reconnect in 5 seconds.
```JS
socket.on('connect_error', (error) => {
    /*
        "xhr poll error" is just the error it give when it can't connect,
        which is usually when the Formbar is not on or you are not on the same network.
    */
    if (error.message == 'xhr poll error') {
        console.log('no connection');
    } else {
            console.log(error.message);
        }

        setTimeout(() => {
            socket.connect();
        }, 5000);
    });
```

# Usage in Python

**IMPORTANT:** When sending websocket requests to Formbar, there are a few differences from the NodeJS way of making requests due to different implementations of SocketIO. When sending multiple arguments to Formbar, you will want to send them as a tuple. Additionally, True or False in Python will be converted to strings. In order to get around this, you will want to send them as numbers. True = 1 and False = 0.

## Sending multiple arguments example with starting polls
```py
# The data sent is within a tuple: ()
sio.emit('startPoll', ("1", False, "", [{"answer":"A","weight":1,"color":"#ff0000"}], {}, 1, [], [], [], [], False))
```


## Add python-socketio[client] library
```py
pip install "python-socketio[client]"
```
```py
import socketio
```

## Set up Formbar URL and API key
```py
# Set your FormbarJS URL and API key
FORMBAR_URL = 'http://172.16.3.159:420' # Example ip
API_KEY = 'get your own api key and put it here'
```

## Prepare socket for API calls
Set the Formbar URL and API key with this. This will attempt to connect to Formbar and authenticate with the API key provided.
```py
sio = socketio.Client()
```

## Connect to the Formbar
To detect when you're connected, listen to the 'connect' event. From here, you can begin emitting and listening to various events.
```py
@sio.event
def connect():
    print('Connected to Formbar')
    sio.emit('getActiveClass')

@sio.on('setClass')
def on_set_class(new_class_id):
    print(f'The user is currently in the class with id {new_class_id}')

sio.connect(FORMBAR_URL, headers={'api': API_KEY})
sio.wait()
```
From here, usage in Python is very much the same as NodeJS. Just remember to send True/False values as numbers and to use tuples as shown at the beginning when sending multiple arguments to Formbar.

# Socket Documentation

## Sending events

These are events that you can send through `socket.emit()`.

### Class Sockets

| Event Name | Parameters | Permissions | Description |
|------------|------------|-------------|-------------|
| `startClass` | _None_ | Teacher Permissions | Starts the class the user is currently in. |
| `endClass` | _None_ | Teacher Permissions | Ends the class the the user is currently in. |
| `joinClass` | `classId: number` | Guest Permissions | Joins a class session. |
| `joinRoom` | `classCode: string` | Guest Permissions | Joins a classroom. |
| `leaveClass` | _None_ | Guest Permissions | Leaves the class session that the user is currently in. This will not completely remove the user from the classroom. |
| `leaveRoom` | _None_ | Guest Permissions | Leaves the classroom the user is currently in. This will completely remove the user from the classroom. |
| `getActiveClass` | _None_ | Guest Permissions | Retrieves & synchronizes the class the API socket is currently in. |
| `isClassActive` | _None_ | Teacher Permissions | Gets whether the class the user is in is active. Returns on same event. |
| `setClassSetting` | `setting: string`<br>`value: any` | Teacher Permissions | Updates a class setting. |
| `regenerateClassCode` | _None_ | Teacher Permissions | Regenerates the class access code. |
| `changeClassName` | `name: string` | Teacher Permissions | Changes the class name. |
| `deleteClass` | `classId: number` | Teacher Permissions | Deletes an owned classroom. |
| `classKickStudent` | `email: string` | Mod/Teacher Permissions | Kicks a student from the class. |
| `classKickStudents` | _None_ | Mod/Teacher Permissions | Kicks all students from the class. |
| `classBanUser` | `email: string` | Mod/Teacher Permissions | Bans a user from the class. |
| `classUnbanUser` | `email: string` | Mod/Teacher Permissions | Unbans a user in the class. |
| `classPermChange` | `userId: number`<br>`newPerm: number` | Mod/Teacher Permissions | Changes a user's class permission. |
| `setClassPermissionSetting` | `permission: string`<br>`level: number` | Manager Permissions | Sets class permission thresholds. |
| `updateExcludedRespondents` | `respondents: number[]` | Teacher Permissions | Updates the list of students excluded from polls. Also automatically excludes offline/break/excluded tagged students. |

### User Sockets

| Event Name | Parameters | Permissions | Description |
|------------|------------|--------------|-------------|
| `getOwnedClasses` | `email: string` | Teacher Permissions | Retrieves the classes that the user owns and returns them on the same event. |
| `logout` | _None_ | Guest Permissions | Logs the current user out. |

### Poll Sockets

#### Structures
These are custom types used in the sockets below.

<a id="type-poll"></a>
#### Poll
```typescript
Poll: {
    status: Boolean,         // Whether poll is active
    responses: Object,       // Response data for each option
    textRes: Boolean,        // Whether text responses are enabled
    prompt: String,          // The poll question/prompt
    weight: Number,          // Poll weight value
    blind: Boolean,          // Whether responses are hidden
    requiredTags: String[],  // Required tags for responding
    studentBoxes: String[],  // Student selection boxes
    lastResponse: Array,     // Previous response data
    allowedResponses: Array, // Permitted response options
    multiRes: Boolean        // Whether multiple responses are allowed
}
```

<a id="type-polloptions"></a>
#### PollOptions
```typescript
PollOptions: {
    answer: String,   // The answer text
    weight: Number,   // The weight of the answer
    color: String     // The color of the answer in hex
}
```

| Event Name | Parameters | Permissions | Description |
|------------|------------|--------------|-------------|
| `startPoll` | `responseNumber: number`<br>`responseTextBox: number`<br>`pollPrompt: string`<br>`polls: `[`PollOptions`](#type-polloptions)`[]`<br>`blind: boolean`<br>`weight: number`<br>`tags: string[]`<br>`boxes: string[]`<br>`indeterminate: string[]`<br>`lastResponse: any[]`<br>`multiRes: boolean`<br>`allowVoteChanges: boolean` | Teacher Permissions | Starts a poll in the current class. Supports legacy args (above) or a single object with equivalent fields. |
| `updatePoll` | `options: object` | Teacher Permissions | Updates poll properties dynamically. Can update status, excludedRespondents, blind, etc. Pass empty object `{}` to clear the poll. |
| `pollResp` | `response: string`<br>`textResponse?: string` | Student Permissions | Responds to a poll in the current class. |
| `classPoll` | `poll: { name, prompt, answers[], textRes, blind, allowVoteChanges, weight, public }` | Teacher Permissions | Saves a new custom poll. |
| `savePoll` | `poll: { ... }`<br>`pollId?: number` | Teacher Permissions | Creates/updates a custom poll. |
| `deletePoll` | `pollId: number` | Teacher Permissions | Deletes a custom poll owned by the user. |
| `setPublicPoll` | `pollId: number`<br>`value: boolean` | Mod Permissions | Sets a custom poll to be public. |
| `sharePollToUser` | `pollId: number`<br>`email: string` | Mod Permissions | Shares a custom poll with a user. |
| `removeUserPollShare` | `pollId: number`<br>`userId: number` | Mod Permissions | Unshares a custom poll from a user. |
| `getPollShareIds` | `pollId: number` | Mod Permissions | Requests the ids of shared polls. |
| `sharePollToClass` | `pollId: number`<br>`classId: number` | Mod Permissions | Shares a custom poll to a class. |
| `removeClassPollShare` | `pollId: number`<br>`classId: number` | Mod Permissions | Unshares a custom poll from a class. |
| `getPreviousPolls` | `index: number` | Teacher Permissions | Retrieves 20 previous polls starting at the given index. Returns on same event. |

### Help Sockets

| Event Name | Parameters | Permissions | Description |
|------------|------------|--------------|-------------|
| `help` | `reason: string` | Guest/Student Permissions | Sends a help ticket with a reason. |
| `deleteTicket` | `studentId: number` | Mod Permissions | Deletes a student's help ticket. |

### Break Sockets

| Event Name | Parameters | Permissions | Description |
|------------|------------|--------------|-------------|
| `requestBreak` | `reason: string` | Student Permissions | Requests a break with a reason in the current class. |
| `endBreak` | _None_ | Student Permissions | Ends the current student's break. |
| `approveBreak` | `isApproved: boolean`<br>`userId: number` | Mod Permissions | Approves a student's break request. |

### Tag Sockets

| Event Name | Parameters | Permissions | Description |
|------------|------------|--------------|-------------|
| `setTags` | `tags: string[]` | Teacher Permissions | Updates the class tag list. |
| `saveTags` | `studentId: number`<br>`tags: string[]` | Teacher Permissions | Saves tags for a specific student. |

### Timer Sockets

| Event Name | Parameters | Permissions | Description |
|------------|------------|--------------|-------------|
| `vbTimer` | _None_ | Guest Permissions | Requests the timer data for the virtual bar (server multicasts current timer). |
| `timer` | `startTime: number`<br>`active: boolean`<br>`sound: boolean` | Teacher Permissions | Starts/updates the server-side timer. |
| `timerOn` | _None_ | Teacher Permissions | Gets whether there is an active timer (responds on same event). |
| `timerSound` | _None_ | Any | Plays when the timer ends and sound is enabled. |

### Update Sockets

| Event Name | Parameters | Permissions | Description |
|------------|------------|--------------|-------------|
| `classUpdate` | _None_ | Guest Permissions | Requests current classroom data. |
| `customPollUpdate` | _None_ | Mod/Teacher Permissions | Requests latest custom poll data for the user. |
| `classBannedUsersUpdate` | _None_ | Teacher Permissions | Requests an updated banned users list. |

### Digipog Sockets

| Event Name | Parameters | Permissions | Description |
|------------|------------|--------------|-------------|
| `awardDigipogs` | `awardData: { userId, amount }` | Teacher Permissions | Awards digipogs to a user. |
| `transferDigipogs` | `transferData: { from, to, amount, reason, pin }` | Student Permissions | Transfers digipogs between two users. |

### Pool Sockets

| Event Name | Parameters | Permissions | Description |
|------------|------------|--------------|-------------|
| `poolCreate` | `data: { name: string, description: string }` | Student Permissions | Creates a new digipog pool. Maximum 5 pools per user. |
| `poolDelete` | `data: { poolId: number }` | Student Permissions | Deletes a pool owned by the user. |
| `poolAddMember` | `data: { poolId: number, userId: number }` | Student Permissions | Adds a member to a pool the user owns. |
| `poolRemoveMember` | `data: { poolId: number, userId: number }` | Student Permissions | Removes a member from a pool the user owns. |
| `poolPayout` | `data: { poolId: number }` | Student Permissions | Distributes pool funds equally among all members. |

### User Info Sockets

| Event Name | Parameters | Permissions | Description |
|------------|------------|--------------|-------------|
| `refreshApiKey` | _None_ | Student Permissions | Regenerates the user's API key. Returns on `apiKeyUpdated` event. |
| `refreshPin` | `newPin: string` | Student Permissions | Updates the user's PIN (4-6 digits). Returns on `pinUpdated` event. |

## Receiving events

These are sockets that you can listen to through `socket.on()`.

### Class Sockets

| Event Name | Parameters | Permissions | Description |
|------------|------------|-------------|-------------|
| `setClass` | `classId: number` | Guest Permissions | Retrieves the current class ID the user is active in. This gets sent after emitting `getActiveClass` as well as any time the user joins a class session. |
| `joinClass` | `response: boolean \| string` | Guest Permissions | Response after attempting to join a class. Returns `true` on success, error message on failure. |
| `isClassActive` | `isActive: boolean` | Teacher Permissions | Returns whether the class is currently active. |
| `changeClassName` | `name: string` | Teacher Permissions | Confirms the class name was changed. |
| `reload` | _None_ | Any | Signals the client to reload the page. |

### User Sockets

#### Structures
These are custom types used in the sockets below.

<a id="type-ownedclass"></a>
#### OwnedClass
```typescript
OwnedClass: {
    name: String,    // Name of the classroom
    id: Number       // Unique identifier of the classroom
}
```

| Event Name | Parameters | Permissions | Description |
|------------|------------|-------------|-------------|
| `getOwnedClasses` | `ownedClasses: `[`OwnedClass`](#type-ownedclass)`[]` | Teacher Permissions | Retrieves the result of the `getOwnedClasses` event. |

### Poll Sockets

#### Structures
These are custom types used in the sockets below.

<a id="type-userpollshares"></a>
#### UserPollShares
```typescript
UserPollShares: {
    pollId: Number,   // The ID of the poll
    userId: Number,   // The ID of the user
    username: String  // The username of the user
}
```

<a id="type-classpollshares"></a>
#### ClassPollShares
```typescript
ClassPollShares: {
    pollId: Number,   // The ID of the poll
    classId: Number,  // The ID of the class
    name: String      // The name of the class
}
```

<a id="type-previouspoll"></a>
#### PreviousPoll
```typescript
PreviousPoll: {
    id: Number,             // Poll ID
    class: Number,          // Class ID
    date: String,           // Date of the poll in format "M/D/YYYY"
    data: {
        prompt: String,     // Poll question/prompt
        names: String[],    // Array of student names who responded
        letter: String[],   // Array of button responses
        text: String[]      // Array of text responses
    }
}
```

| Event Name | Parameters | Permissions | Description |
|------------|------------|--------------|-------------|
| `startPoll` | _None_ | Guest Permissions | Alerts the client that a poll has started. |
| `getPollShareIds` | `userPollShares: `[`UserPollShares`](#type-userpollshares)`[]`<br>`classPollShares: `[`ClassPollShares`](#type-classpollshares)`[]` | Mod Permissions | Returns the requested shared poll ids. |
| `getPreviousPolls` | `previousPolls: any[]`<br>`totalCount: number` | Teacher Permissions | Returns paged previous polls for the class. |
| `classPollSave` | `pollId: number` | Teacher Permissions | Returns the poll ID after successfully saving a custom poll. |

### Sound Events

These events are emitted to play sounds on the client.

| Event Name | Parameters | Permissions | Description |
|------------|------------|-------------|-------------|
| `joinSound` | _None_ | Any | Plays when a student joins the class. |
| `leaveSound` | _None_ | Any | Plays when a student leaves or is kicked from the class. |
| `kickStudentsSound` | _None_ | Any | Plays when all students are kicked from the class. |
| `helpSound` | _None_ | Any | Plays when a student sends a help ticket. |
| `startClassSound` | _None_ | Any | Plays when a class session starts. |
| `endClassSound` | _None_ | Any | Plays when a class session ends. |
| `pollSound` | _None_ | Any | Plays when a new poll is created. |
| `removePollSound` | _None_ | Any | Plays when a poll is removed. |

### Timer Sockets

#### Structures
These are custom types used in the sockets below.

<a id="type-timedata"></a>
#### TimeData
```typescript
TimeData: {
    timeLeft: Number,    // Seconds remaining on timer
    startTime: Number,   // Initial timer duration in seconds
    sound: Boolean,      // Whether sound should play when timer ends
    active: Boolean      // Whether timer is currently running
}
```

| Event Name | Parameters | Permissions | Description |
|------------|------------|--------------|-------------|
| `vbTimer` | `newTimeData: `[`TimeData`](#type-timedata) | Guest Permissions | Retrieves the current timer data for the virtual bar. |
| `timerOn` | `time: boolean` | Teacher Permissions | Returns whether or not there is an active timer. |
| `timerSound` | _None_ | Any | Plays when the timer ends and sound is enabled. |

### Update Sockets

#### Structures
These are custom types used in the sockets below.

<a id="type-custompolldata"></a>
#### CustomPollData
```typescript
CustomPollData: {
    publicPolls: Number[],      // Array of poll IDs that are public
    classroomPolls: Number[],   // Array of poll IDs shared with the classroom
    userCustomPolls: Number[],  // Array of poll IDs the user has access to (owned + shared)    
    customPollsData: {          // Object containing poll data
        [polId: number]: {
            id: Number,
            owner: Number,
            name: String,
            prompt: String,
            answers: String[],  // Parsed from JSON
            textRes: Boolean,
            blind: Boolean,
            weight: Number,
            public: Boolean
        }
    }
}
```

<a id="type-quiz"></a>
#### Quiz
Quizzes are not currently functional.
```typescript
Quiz: {
    questions: String[],        // Array of quiz questions
    totalScore: Number,         // Maximum possible score
    numOfQuestions: Number,     // Total number of questions
    pointsPerQuestion: Number   // Score per question (totalScore / numOfQuestions)
}
```

<a id="type-plugin"></a>
#### Plugin
```typescript
Plugin: {
    id: Number,      // The plugin's ID
    name: String,    // The plugin's name
    url: String      // The plugin's URL
}
```

<a id="type-previouspoll-update"></a>
#### PreviousPoll
```typescript
PreviousPoll: {
    id: Number,             // Poll ID
    class: Number,          // Class ID
    date: String,           // Date of the poll in format "M/D/YYYY"
    data: {
        prompt: String,     // Poll question/prompt
        names: String[],    // Array of student names who responded
        letter: String[],   // Array of button responses
        text: String[]      // Array of text responses
    }
}
```

<a id="type-classpermissions"></a>
#### ClassPermissions
```typescript
ClassPermissions: {
    [permission: string]: Number    // Permission level required for each action
}
```

<a id="type-classroom"></a>
#### Classroom
```typescript
Classroom: {
    id: Number,
    className: String,
    isActive: Boolean,
    students: {
        [username: String]: {
            username: String,
            tags: String,                   // Comma-separated list of tags
            classPermissions: Number,       // Permission level
            activeClasses: String[],        // List of active class IDs
        }
    },
    sharedPolls: Number[],                  // List of shared poll IDs
    poll: Poll,                             // Current poll data
    key: String,                            // Class key
    lesson: Object,                         // Lesson data
    activeLesson: Boolean,                  // Whether a lesson is active
    currentStep: Number,                    // Current lesson step
    quiz: Boolean,                          // Whether a quiz is active
    mode: String,                           // Current class mode
    permissions: ClassPermissions,          // Class permission data
    pollHistory: PreviousPoll[],            // List of previous poll data
    tagNames: String[],                     // Available tags for the class
    settings: {
        mute: Boolean,
        filter: String,
        sort: String,
    },
    timer: TimeData                         // Timer data
}
```

<a id="type-user"></a>
#### User
```typescript
User: {
    id: Number,
    username: String,
    permissions: Number,
    displayName: String
}
```

| Event Name | Parameters | Permissions | Description |
|------------|------------|--------------|-------------|
| `classUpdate` | `classroomData: `[`Classroom`](#type-classroom) | Guest Permissions | Sends the client new classroom data. |
| `customPollUpdate` | `customPollData: `[`CustomPollData`](#type-custompolldata) | Mod/Teacher Permissions | Sends the client new custom poll data. |
| `classBannedUsersUpdate` | `bannedUserData: string[]` | Teacher Permissions | Sends the client an updated banned users list. |
| `managerUpdate` | `user: `[`User`](#type-user)`[]`<br>`classrooms: `[`Classroom`](#type-classroom)`[]` | Manager Permissions | Sends the client data needed for the manager panel. |
| `apiKeyUpdated` | `newKey: string` | Student Permissions | Emitted after `refreshApiKey`. |
| `pinUpdated` | `newPin: string` | Student Permissions | Emitted after `refreshPin`. |

### Digipog Sockets

| Event Name | Parameters | Permissions | Description |
|------------|------------|--------------|-------------|
| `awardDigipogsResponse` | `result: { success: boolean, message: string }` | Teacher Permissions | Result after awarding digipogs. |
| `transferResponse` | `result: { success: boolean, message: string }` | Student Permissions | Result after transferring digipogs. |

### Pool Sockets

| Event Name | Parameters | Permissions | Description |
|------------|------------|--------------|-------------|
| `poolCreateResponse` | `response: { success: boolean, message: string }` | Student Permissions | Result after creating a pool. |
| `poolDeleteResponse` | `response: { success: boolean, message: string }` | Student Permissions | Result after deleting a pool. |
| `poolAddMemberResponse` | `response: { success: boolean, message: string }` | Student Permissions | Result after adding a member to a pool. |
| `poolRemoveMemberResponse` | `response: { success: boolean, message: string }` | Student Permissions | Result after removing a member from a pool. |
| `poolPayoutResponse` | `response: { success: boolean, message: string }` | Student Permissions | Result after pool payout. |

### General Events

| Event Name | Parameters | Permissions | Description |
|------------|------------|--------------|-------------|
| `message` | `message: string` | Any | General message from the server (info, success, warnings). |
| `error` | `error: string` | Any | Error message from the server. |
