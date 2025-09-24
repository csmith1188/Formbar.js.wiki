
Follow these instructions to run Formbar.js on your local machine for development or testing.

# Setup 

Basic set up for Formbar.js. This is required for Formbar.js to run properly on your local machine.

## Prerequisites

- [Node.js](https://nodejs.org/) (Version 14.x or higher recommended)
- [npm](https://www.npmjs.com/get-npm) (Usually comes with Node.js)
- [Git](https://git-scm.com/) (To clone the repository)

## 1. Clone the Repository

If you have not already, clone Formbar.js from GitHub:

```bash
git clone https://github.com/csmith1188/Formbar.js.git
cd Formbar.js
```

This will download the main branch. If you want to develop for Formbeta, you can use the RC (Release Candidate, most recent stable)...
```bash
git switch RC
```
... or the DEV branch (experimental testing branch).
```bash
git switch DEV```

> Note: This will clone only the DEV branch. If you need the full repo, clone from `https://github.com/csmith1188/Formbar.js`

## 2. Install Dependencies

Install the necessary Node.js packages:

```bash
npm install
```

## 3. Configure Environmental Variables

Copy and edit the .env file provided:

```bash
cp .env-template .env
# Edit .env as needed in your preferred editor
```

## 4. Run Database Init

Initialize the database:

```bash
npm run init-db
```

## 5. Start the Application

To begin using Formbar.js, run the following command. If you have followed all the steps successfully, you will now be running Formbar.js locally

```bash
node app
```

Congrats! You are now running Formbar.js locally.

# Advanced Setup

Advanced set up for Formbar.js. This is not required for Formbar.js to run properly on your local machine.

> Note: All instructions will assume you have completed the normal set up and will omit such instructions simplicity's sake.

## Prerequisites 

- [Google Cloud Console](https://console.cloud.google.com)
- An email to send automatic mail from

> Note: Skip to step 5 if only setting up the email.

## 1. Create a Google Cloud Project

If you have not already, navigate to Google Cloud Console and create a Google Cloud Project by clicking the `Select a project` button on the top left.

> Note: When prompted to name your new project, preferably name it something appropriate, such as `FormbarOAuth`

## 2.  Enable the People API

In the dashboard, go to `APIs & Services` > `Library`. Search for `Google People API` and enable it.

## 3. Configure OAuth Consent Screen

Go to `APIs & Services` > `OAuth consent screen`. Click on `Get Started`. Fill out required info and save.

## 4. Create the OAuth Credentials

Go to `APIs & Services` > `Credentials`. Click `Create Credentials` > `OAuth client ID`. Select application type `Web Application`.

When configuring the URIs, they should be the following:

- Authorized JavaScript Origins: `http://localhost:420`
- Authorized redirect URIs: `http://localhost:420/auth/google/callback`

## 5. Update the `.env` file

Copy the `Client ID` and `Client secret` from your OAuth credentials.
Update the following variables in the `.env` file:

```env
# For the email API
EMAIL_ENABLED='true' # Update to true
EMAIL_USER='example-mailer@example.com' # Replace with your automailer email
EMAIL_PASSWORD='example-password' # Replace with your automailer email password
# For the Google API
GOOGLE_OAUTH_ENABLED='true' # Update to true.
GOOGLE_CLIENT_ID='example-id.apps.googleusercontent.com' # Replace with your Client ID.
GOOGLE_CLIENT_SECRET='example-client_secret' # Replace with your Client secret.
```

> Note: Only update the relevant information below the API comments for the functionality you wish to enable.

## 6. Start the Application

Run Formbar.js to ensure you have completed the advanced set up properly

```bash
node app
```

If you have, you should no longer see the relevant messages for the functionality you enabled.

Congrats! Your local instance of Formbar should have its full functionality. 