
Follow these instructions to run Formbar.js on your local machine for development or testing.

# Setup 

## Prerequisites

- [Node.js](https://nodejs.org/) (Version 14.x or higher recommended)
- [npm](https://www.npmjs.com/get-npm) (Usually comes with Node.js)
- [Git](https://git-scm.com/) (To clone the repository)

## 1. Clone the Repository

If you have not already, clone Formbar.js from GitHub:

```bash
git clone https://github.com/csmith1188/Formbar.js/tree/DEV
cd Formbar.js
```
> This will clone only the DEV branch. If you need the full repo, clone from `https://github.com/csmith1188/Formbar.js`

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

> This is to instruct on setting up both Formbar.js email functionality and Google OAuth capabilities. Formbar.js does not require these to work. All instructions will assume you have completed the normal set up and will omit all instructions to do so for simplicity.

## Google OAuth 2.0

Formbar allows for users to sign in using Google OAuth 2.0. To enable Google OAuth, follow the below instructions.

### Prerequisites 

- [Google Cloud Console](https://console.cloud.google.com)

### 1. Create a Google Cloud Project

If you have not already, navigate to Google Cloud Console and create a Google Cloud Project by clicking the `Select a project` button on the top left.

> When prompted to name your new project, preferably name it something appropriate, such as `FormbarOAuth`

### 2.  Enable the People API

In the dashboard, go to `APIs & Services` > `Library`. Search for `Google People API` and enable it.

### 3. Configure OAuth Consent Screen

Go to `APIs & Services` > `OAuth consent screen`. Click on `Get Started`. Fill out required info and save.

> W.I.P.