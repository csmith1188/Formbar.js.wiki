# Usage in NodeJS
```
This page is a Work in progress, not everything will be complete or up to date.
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
Set the Formbar url and api key with this.
This will also try to connect to the Formbar.
```JS
const socket = io(FORMBAR_URL, {
	extraHeaders: {
		api: API_KEY
	}
});
```

## Connect to the Formbar
Do this to detect when you connect
```JS
socket.on('connect', () => {
	console.log('connected');
	// This will get the class you are logged into.
	socket.emit('getUserClass', { api: API_KEY });
});
```
This will check if there is a connection error and attempt to reconnect in 5 seconds.
```JS
socket.on('connect_error', (error) => {
	/*
		"xhr poll error" is just the error it give when it can't connect,
		which is usually when the Formbar is not on or you are not on the same network.
	*/
	if (error.message == 'xhr poll error') console.log('no connection');
	// This is an error from the Formbar such as "not a valid API key".
	else console.log(error.message);

	setTimeout(() => {
		socket.connect();
	}, 5000);
});
```
This happens when Formbar sends your class back.
If there is an error it will log it and try again in 5 seconds.
If there is not an error and it returns your class it will join your class.
```JS
socket.on('getUserClass', (userClass) => {
	if (userClass.error) {
		console.log(userClass.error);
		setTimeout(() => {
			socket.emit('getUserClass', { api: API_KEY });
		}, 5000);
	} else if (userClass) {
		classCode = userClass;
		socket.emit('joinRoom', classCode);
	}
});
```
When the class ends, it leaves the class, and attempts to get your class again.
```JS
socket.on('classEnded', () => {
	socket.emit('leave', classCode);
	classCode = '';
	socket.emit('getUserClass', { api: API_KEY });
});
```

## Make the a request
Emit the data you are trying to get when you join the class. In this example I will be using vbUpdate.
```JS
socket.on('joinRoom', (classCode) => {
	if (classCode) {
		socket.emit('vbUpdate');
	}
});
```
This is how you get the data after you request it.
```JS
socket.on('vbUpdate', (data) => {
	console.log(data);
});
```