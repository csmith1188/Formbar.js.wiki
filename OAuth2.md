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

### Oauth2 Login


