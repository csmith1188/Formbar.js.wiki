# Hosting Formbar.js Locally

To run Formbar.js from your local machine, follow the below steps.


## Prerequisites
Before you begin, ensure you have the following installed on your computer:

- **Node.js**: Download and install the latest version of Node from the Node.js Official Website at https://nodejs.org/.
- **Git**: If you don’t have Git installed, install the latest version of Git from the Git Official Website at https://git-scm.com/.
- **Google Cloud Project**: Create a Google Cloud project for Google Oauth. There will be steps to start a Google Cloud Project of your own.

> Note: Node.js is the only required prerequisite. There will be steps to work around the other prerequisites. 

## Steps to Set Up Formbar.js

### 1. Clone the Repository
**Cloning _With_ Git**
1. Open a terminal or command prompt.
2. Navigate to the directory where you want to store the project.
3. Run the following command to clone the repository:

   ```bash
   git clone https://github.com/your-username/Formbar.js.git
   ```
**Cloning _Without_ Git**
1. Navigate to Formbar.js's homepage at https://github.com/csmith1188/Formbar.js.
2. Click on `Code`.
3. Under the `Local` tab, click `Download Zip`.
4. Once the zip has finished downloading, extract the zip to your desired location.

### 2. Install Dependencies
1. Navigate into the project directory:

   ```bash
   cd Formbar.js
   ```
2. Run the following command to install the required dependencies:

   ```bash
   npm i
   ```

### 3. Setting Up `.env`: Email Verification
> Note: This step is optional. It is only required for email verification. If you do not wish to use email verification, skipping this step will still allow for you to run Formbar.js locally.
1. In the root directory of the project, copy the file named `.env-template` and rename it to `.env`.
2. Open the `.env` file in a text editor and edit the following variables:

   ```env
   EMAIL_USER=your-email@example.com
   EMAIL_PASSWORD=your-email-password
   LOCATION=http://x.x.x.x
   ```
   Replace the placeholders with:
   - **EMAIL_USER**: Your email address.
   - **EMAIL_PASSWORD**: Your email account password.
   - **LOCATION**: The IP address of your computer on the local network (e.g., `http://192.168.0.101`). Ensure you put in the right internet protocol for your location.

### 4. Set Up Google Oauth
> Note: This step is optional. It is only required for Google Oauth. If you do not wish to use Google Oauth, skipping this step will still allow for you to run Formbar.js Locally

**Setting Up _With_ a Previous Project**
1. Go to the Google API Console at https://console.developers.google.com/
2. Select your project.
3. In your project, click `+ Enable APIs and Services`.
4. Search for and enable the Google+ API.
5. Navigate to the "Credentials" tab.
6. Edit your OAuth 2.0 Client ID configuration.
7. Add `http://localhost:420` or the URL you wish to use for Formbar as an authorized redirect URI.

**Setting Up _Without_ a Previous Project**
1. Go to the Google API Console at https://console.developers.google.com/.
2. Create a new project.
3. In your new project, click `+ Enable APIs and Services`.
4. Search for and enable the Google+ API.
5. Set up the oauth consent screen.
6. Create Oauth credentials.
7. Add `http://localhost:420` or the URL you wish to use for Formbar as an authorized redirect URI.

### 4. Setting Up `.env`: Google Oauth
> Note: This step is optional. It is only required for Google Oauth. If you do not wish to use Google Oauth, skipping this step will still allow for you to run Formbar.js Locally

1. If you have not already, in the root directory of the project, copy the file named `.env-template` and rename it to `.env`.
2. Open the `.env` file in a text editor and edit the following variables:

   ```env
   GOOGLE_CLIENT_ID=example-id.apps.googleusercontent.com
   GOOGLE_CLIENT_SECRET=example-client_secret
   ```
   Replace the placeholders with:
   - **GOOGLE_CLIENT_ID**: Your Google Project client ID
   - **GOOGLE_CLIENT_SECRET**: Your Google Project client secret
   You will find these in your Google Oauth project.

### 5. Using the Application

**Starting**:

When in the Formbar directory in your terminal, run the following command to start the application:
   ```bash
   node app
   ```

If everything is set up correctly, the application will start running. The terminal will notify you of the port it is running on. You can access Formbar from your browser using the local server address (e.g., `http://localhost:420`).

**Closing**:

In the same terminal you started Formbar in, press Ctrl+C to close the application.

## Using Formbar Locally with Other Applications
When testing Frombar locally with other local programs, be sure to include the CORS policy headers to allow requests from Formbar.
An example of this in JS is:
```js
function createServer() {
	const app = express();
	const http = require("http").createServer(app);
	const io = require("socket.io")(http, {
		cors: {
			origin: "*",
			methods: ["GET", "POST"]
		}
	});

	return { app, io, http };
};
```

## Troubleshooting
- **Missing Dependencies**: Ensure you ran `npm i` in the correct directory.
- **Port Issues**: If `localhost:420` doesn’t work, ensure no other service is using port `420`.
- **Incorrect .env**: If the email verification doesn't work, but you have set up your `.env` file, ensure the file's information is correct

If you encounter any issues not covered here, feel free to submit a ticket on the Formbar.js GitHub Issues page at https://github.com/csmith1188/Formbar.js/issues.

---

Congratulations! If all these steps have been followed, Formbar.js should now run on your local machine.
