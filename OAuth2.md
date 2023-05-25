# Uses
## Add to your Program
### Overview
* You will need three endpoints
* A module (JWT)
* jsonwebtoken

### Installing Packages
To install to node application                     
`npm i jsonwebtoken`                                        
To import to javascript file  
`const jwt = require('jsonwebtoken');`  

### API Token
Everyone who creates an account will get an API token. That token can be used to connect with formbar to make plugin applications. It also allows you to connect to our oauth2 authentication service.  
To fund your specific key advance to the /apikey endpoint of formbar. The key should be stated there. Copy that and secure that token any way possible within your application. Every time you use our oauth2 service you will need to send that token.

### Request Login
A typical oauth2 request would look like this:  
`http://{formbar address}/oauth/login?redurl={redirect url (the place of return from formbar)}&api={apikey}`  
You need the formbar address and add the /oauth/login to access the service. You will also need to have an endpoint setup to receive the data. Lastly, you need the API key given from formbar.

### Return Login
The oauth2 service will take the login information from the user and verify if the user has an account. It will sign a token with three values. The values are username, permissions, and lastly the expire time.  
In order to access said information, you will need the jwt module. Access the url parameters returned to you. It will be a token. The parameter name will be token. With this token you will use the jwt module to decode it and receive the information.  
`data = jwt.decode(token, {apikey})`  
Data will look like the following:  
`{username: {username}, permissions: {user permissions}, exp: {token expire time}}`  
To access that just set it to a variable and use like an object.


