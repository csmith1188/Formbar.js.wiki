# Usage in NodeJS
```
This page is a work in progress, not everything will be complete or up to date.
```
## Add socket.io-client library
```bash
npm i socket.io-client
```
```JS
const { io } = require('socket.io-client');
```
## Set up constants
Set the address for the FormbarJS instance you wish to connect to, and your API Key...
```JS
const FORMBAR_URL = 'http://172.16.3.159:420/';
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
```JS
socket.on('connect', () => {
    console.log('Connected');
    socket.emit('getActiveClass');
});

socket.on('setClass', (newClassId) => {
    console.log(`The user is currently in the class with id ${newClassId}`);
});
```

## Making a request
Firstly, we're going to emit an event to join a class session. This requires the user to be in the classroom before making the request. To join a classroom for the first time, you would use the `joinClassroom` event with a class code instead.<br>
NOTE: joinClass and joinClassroom is not implemented yet
```JS
let classId = 1; // Class Id here
let classCode = 'vmnt' // If you're not already in the classroom, you can join it by using the class code.
socket.emit('joinClass', classId);
socket.on('joinClass', (response) => {
    // If joining the class is successful, it will return true.
    if (response == true) {
        console.log('Successfully joined class')
        socket.emit('vbUpdate')
    } else {
        // If not, try to join the classroom with the class code.
	socket.emit('joinClassroom', classCode);
	console.log('Failed to join class: ' + response)
    }
});
```

After requesting data by emitting `vbUpdate`, you can listen for the data like this. This is the same way the `joinClass` event works above.<br>
The code below will log the virtual bar data.
```JS
socket.on('vbUpdate', (data) => {
    console.log(data);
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
	else {
            console.log(error.message);
        }      

	setTimeout(() => {
		socket.connect();
	}, 5000);
});
```

# Socket Documentation

## Class Sockets

### Sending events

| Event Name | Parameters | Permissions | Description |
|------------|------------|-------------|-------------|
| `startClass` | _None_ | Teacher Permissions | Starts the class the user is currently in. |
| `endClass` | _None_ | Teacher Permissions | Ends the class the the user is currently in. |
| `leaveClass` | _None_ | Guest Permissions | Leaves the class session that the user is currently in. This will not completely remove the user from the classroom. |
| `leaveClassroom` | _None_ | Guest Permissions | Leaves the classroom the user is currently in. This will completely remove the user from the classroom. |
| `getActiveClass` | _None_ | Guest Permissions | Retrieves the class the user is currently in. |
| `isClassActive` | _None_ | Teacher Permissions | Gets whether the class the user is in is active. |
| `doStep` | Index: Number | Mod Permissions | Begins the step in the classroom at the index specified. Example: Creating a poll or lesson. |

### Receiving events

| Event Name | Parameters | Permissions | Description |
|------------|------------|-------------|-------------|
| `setClass` | classId: Number | Guest Permissions | Retrieves the current class ID the user is active in. This gets sent after emitting `getActiveClass` as well as any time the user joins a class session. |

## User Sockets

### Sending events

| Event Name | Parameters | Permissions | Description |
|------------|------------|--------------|-------------|
| `getOwnedClasses` | username: String | Teacher Permissions | Retrieves the classes that the user owns. |
| `deleteUser` | userId: Number | Manager Permissions | Deletes a user from Formbar. |
| `logout` | _None_ | Guest Permissions | Logs the current user out. |

## Poll Sockets

### Sending events

| Event Name | Parameters | Permissions | Description |
|------------|------------|--------------|-------------|
| `startPoll` | responseNumber: Number<br> responseTextBox: Number<br> pollPrompt: String<br> polls: TODO<br>  | Teacher Permissions | Starts a poll in the current class. |
| `pollResp` | response: String<br> textResponse: String | Student Permissions | Responds to a poll in the current class. |
| `savePoll` | poll: TODO<br> pollId: Number | Teacher Permissions | Saves a custom poll to the database. |
| `setPublicPoll` | pollId: Number<br> value: TODO | Mod Permissions | TODO |
| `previousPollDisplay` | pollIndex: Number | Teacher Permissions | TODO |
| `sharePollToUser` | pollId: Number<br> username: String | Mod Permissions | TODO |
| `removeUserPollShare` | pollId: Number<br> userId: Number| Mod Permissions | TODO |
| `removeClassPollShare` | pollId: Number<br> classId: Number | Mod Permissions | TODO |
| `getPollShareIds` | pollId: Number | Mod Permissions | TODO |
| `sharePollToClass` | pollId: Number<br> classId: Number | Mod Permissions | TODO |

### Receiving events

| Event Name | Parameters | Permissions | Description |
|------------|------------|--------------|-------------|
| `startPoll` | _None_ | Guest Permissions | Alerts the client that a poll has started. |

## Help Sockets

### Sending events

| Event Name | Parameters | Permissions | Description |
|------------|------------|--------------|-------------|
| `help` | reason: String | Guest Permissions | Sends a help ticket with a reason. |
| `deleteTicket` | username: String | Mod Permissions | Deletes a student's help ticket. |

## Break Sockets

### Sending events

| Event Name | Parameters | Permissions | Description |
|------------|------------|--------------|-------------|
| `requestBreak` | reason: String | Student Permissions | Requests a break with a reason in the current class. |
| `approveBreak` | isApproved: Boolean<br> username: String | Mod Permissions | Approves a student's break request. |
| `endBreak` | _None_ | Student Permissions | Ends the current student's break. |

## Plugin Sockets

### Sending events
| Event Name | Parameters | Permissions | Description |
|------------|------------|--------------|-------------|
| `addPlugin` | name: String<br> url: String | Teacher Permissions | Adds a plugin to the database. |
| `removePlugin` | pluginId: Number | Teacher Permissions | Removes a plugin from the database. |
| `changePlugin` | pluginId: Number<br> name: String<br> url: String | Teacher Permissions | Modifies a plugin in the database. |

## Tag Sockets

### Sending events

| Event Name | Parameters | Permissions | Description |
|------------|------------|--------------|-------------|
| `newTag` | tagName: String | Teacher Permissions | Adds a tag to the database for the class. |
| `removeTag` | tagName: String | Teacher Permissions | Removes a tag from the database for the class. |
| `saveTags` | studentId: Number<br> tags: String[]<br> username: String | Teacher Permissions | Saves a tag to a user in the class. |

## Timer Sockets

### Sending events

| Event Name | Parameters | Permissions | Description |
|------------|------------|--------------|-------------|
| `vbTimer` | TODO | Guest Permissions | Asks for the timer data for the virtual bar. |
| `timer` | startTime: Number<br> active: Boolean<br> sound: Boolean | Teacher Permissions | Starts a timer. |
| `timerOn` | _None_ | Teacher Permissions | Gets whether there is an active timer. |

### Receiving events

| Event Name | Parameters | Permissions | Description |
|------------|------------|--------------|-------------|
| `vbTimer` | newTimeData: TODO | Guest Permissions | Retrieves the current timer data for the virtual bar. |
| `timerOn` | time: Boolean | Teacher Permissions | Returns whether or not there is an active timer. |

## Update Sockets

### Sending events

| Event Name | Parameters | Permissions | Description |
|------------|------------|--------------|-------------|
| `pollUpdate` | _None_ | Student Permissions | Sends the current class poll to the rest of the class. |
| `modeUpdate` | _None_ | Student Permissions | Sends the current class mode to the rest of the class. |
| `quizUpdate` | _None_ | Student Permissions | Sends the current class quiz to the rest of the class. NOTE: This is currently non-functional. |
| `lessonUpdate` | _None_ | Student Permissions | Sends the current class lesson to the rest of the class. NOTE: This is currently non-functional. |
| `vbUpdate` | _None_ | Guest Permissions | Updates the virtual bar and sends the information to the rest of the class. |
| `customPollUpdate` | TODO | Mod Permissions | Sends the custom polls to the selected user. |
| `pluginUpdate` | _None_ | Student Permissions | Sends the current plugins in the class to the rest of the class. |
| `cpUpdate` | _None_ | Mod Permissions | Sends the current class permissions to the rest of the class. |
| `classBannedUsersUpdate` | TODO | Teacher Permissions | Sends the current banned users to the rest of the class. |
| `managerUpdate` | _None_ | Manager Permissions | Retrieves all the information needed for managers. |
| `modeChange` | TODO | Teacher Permissions | Changes the mode that the class is currently in. |
| `ipUpdate` | _None_ | Manager Permissions | Updates the whitelist and blacklist list for ips. |

### Receiving events

| Event Name | Parameters | Permissions | Description |
|------------|------------|--------------|-------------|
| `pollUpdate` | newPoll: TODO | Student Permissions | Sends the client new poll data. |
| `modeUpdate` | newMode: TODO | Student Permissions | Sends the client the new mode that the class is in. |
| `quizUpdate` | newQuiz: TODO | Student Permissions | Sends the client new class quiz data. |
| `vbUpdate` | newPollsData: TODO | Guest Permissions | Sends the client new virtual bar data. |
| `customPollUpdate` | TODO | Mod Permissions | Sends the client new custom poll data. |
| `pluginUpdate` | TODO | Student Permissions | Sends the client new plugin data. |
| `cpUpdate` | newClassroom: TODO | Mod Permissions | Sends the client new class permission data. |
| `classBannedUsersUpdate` | TODO | Teacher Permissions | Sends the client an updated banned users list. |
| `managerUpdate` | TODO | Manager Permissions | Sends the client data needed for the manager panel. |

## IP Sockets

### Sending events

| Event Name | Parameters | Permissions | Description |
|------------|------------|--------------|-------------|
| `addIp` | type: String ("whitelist" or "blacklist")<br> ip: String | Manager Permissions | Adds an IP to the whitelist or blacklist. |
| `removeIp` | type: String ("whitelist" or "blacklist")<br> id: Number | Manager Permissions | Removes an IP from the whitelist or blacklist. |
| `changeIp` | type: String ("whitelist" or "blacklist")<br> id: Number<br> ip: String | Manager Permissions | Changes an IP on the whitelist or blacklist list. |
| `toggleIpList` | type: String ("whitelist" or "blacklist") | Manager Permissions | Toggles the IP list between whitelist and blacklist. |