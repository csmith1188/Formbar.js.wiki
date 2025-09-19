# Hosting Formbar.js Locally

Follow these instructions to run Formbar.js on your local machine for development or testing.

## Setup 

### Prerequisites

- [Node.js](https://nodejs.org/) (version 14.x or higher recommended)
- [npm](https://www.npmjs.com/get-npm) (Usually comes with Node.js)
- [Git](https://git-scm.com/) (To clone the repository)

### 1. Clone the Repository

If you haven’t already, clone Formbar.js from GitHub:

```bash
git clone https://github.com/csmith1188/Formbar.js/tree/DEV
cd Formbar.js
```
> This will clone only the DEV branch. If you need the full repo, clone from `https://github.com/csmith1188/Formbar.js`

### 2. Install Dependencies

Install the necessary Node.js packages:

```bash
npm install
```

### 3. Configure Environmental Variables

Copy and edit the .env file provided:

```bash
cp .env-template .env
# Edit .env as needed in your preferred editor
```

### 4. Run Database Init

Initialize the database:

```bash
npm run init-db
```

### 5. Start the Application

To begin using Formbar.js, run the following command. If you have followed all the steps successfully, you will now be running Formbar.js locally

```bash
node app
```

Congrats! You are now running Formbar.js locally.

## Advanced Setup

> This is to instruct on setting up both Formbar.js email functionality and Google Oauth capabilities. Formbar.js does not require these to work.

### 6. 

> This page is a W.I.P.