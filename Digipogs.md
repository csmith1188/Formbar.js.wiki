# Using Digipogs in an Application
Digipogs are able to be used in applications unrelated to Formbar. The following steps will walk through how to add Digipogs to an application.

## What are Digipogs?
Digipogs are a virtual currency used alongside and within Formbar. Digipogs can be transferred, spent, and earned by users on Formbar and related applications. When making a purchase, a percentage of Digipogs is lost between the transaction. They are based on an in-class currency called Pogs — yes, like the 90s game. Digipogs are worth 1/100th of a real Pog, and can be exchanged for one full pog. The current Digipog loss rate in transactions is 50%.

## Getting the public key
In order to get the public key from Formbar, you must go to the `/certs` endpoint. It's recommended to place this key in the `.env` file of your application.

## 1. Install dependencies
Assuming you already have an application to use Digipogs with, you will need to install the necessary dependencies for your application. For this project, you will need `express`, `dotenv`, and `jsonwebtoken`:
```shell
npm i express dotenv jsonwebtoken
```

## 2. Setting up `.env` file
Create a new file in the project directory named .env. Within it, add the following:
```env
FORMBAR_ADDRESS=http://localhost:420
PUBLIC_KEY="-----BEGIN PUBLIC KEY-----\n...\n-----END PUBLIC KEY-----\n" # Get the Formbar public key from /certs
```

## 3. Setting up variables
```js
const express = require('express');
const dotenv = require('dotenv');
const jwt = require('jsonwebtoken');
dotenv.config();

const app = express();
const FORMBAR_ADDRESS = process.env.FORMBAR_ADDRESS || 'http://localhost:420';
const PUBLIC_KEY = process.env.PUBLIC_KEY || '';
```

## 4. Handling the transferring

### 1a. Create a transfer payload
```js
const payload = {
    from: 1,                // Sender user ID
    to: 2,                  // Recipient user ID
    amount: 20,             // Amount of digipogs to transfer
    pin: 1234,              // Sender's PIN
    reason: 'Transfer',     // Reason for transfer
};
```

### 2a. Make the HTTP request
```js
const transferResult = await fetch(`${FORMBAR_ADDRESS}/api/digipogs/transfer`, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(payload),
});

// Get the token from the response and check it exists
const { token } = await transferResult.json();
if (!token) {
    return;
}

// Ensure the token is from Formbar
// If it's not, then this will error
let decoded = null;
try {
    decoded = jwt.verify(token, PUBLIC_KEY, { algorithms: ['RS256'] });
} catch {
    return;
}
```

## 5. Example Application
In practice, this would look something like this. This creates an application that allows people to send a post request to `/transfer` with the required fields, and it will return the decoded JWT response from Formbar.
```js
const express = require('express');
const dotenv = require('dotenv');
const jwt = require('jsonwebtoken');
dotenv.config();

const app = express();
const FORMBAR_ADDRESS = process.env.FORMBAR_ADDRESS || 'http://localhost:420';
const PUBLIC_KEY = process.env.PUBLIC_KEY || '';

app.use(express.json());

app.post('/transfer', async (req, res) => {
    try {
        const { from, to, amount, pin, reason } = req.body || {};
        if (!from || !to || !amount || pin == null) {
          res.status(400).json({ ok: false, error: 'Missing required fields' });
          return;
        }

        const payload = {
            from: Number(from),
            to: Number(to),
            amount: Number(amount),
            pin: Number(pin),
            reason: String(reason || 'Transfer'),
        };

        // Get the token from the response and check it exists
        const transferResult = await fetch(`${FORMBAR_ADDRESS}/api/digipogs/transfer`, {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify(payload),
        });

        const { token } = await transferResult.json();
        if (!token) {
            res.status(transferResult.status).json({ ok: false, error: 'Invalid response (no token)' });
            return;
        }

        // Ensure the token is from Formbar
        // If it's not, then this will error
        let decoded = null;
        try {
            decoded = jwt.verify(token, PUBLIC_KEY, { algorithms: ['RS256'] });
        } catch {
            res.status(200).json({ ok: false, error: 'JWT verify failed', token });
            return;
        }

        // Send the decoded response
        res.json(decoded);
    } catch (err) {
        res.status(502).json({ ok: false, error: 'HTTP request to Formbar failed', details: err?.message || String(err) });
    }
});

app.listen(3000, () => console.log('App running on http://localhost:3000'));
```