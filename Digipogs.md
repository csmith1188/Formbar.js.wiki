# Digipogs
Digipogs are digital [pogs](https://en.wikipedia.org/wiki/Milk_caps_(game)). Pogs are coin-shaped toys whose history and explanation are beyond the scope of this documentation. For the purposes of Formbar, digipogs are a currency that can be earned by interacting with the Formbar, and can be transferred to other users, presumably in exchange for some other good or service.

Each student's Digipogs and Pog Meter status can be seen on their profile.

## Earning
When you submit an answer to a poll for the first time, your "Pog Meter" increases. Teachers may configure certain questions and responses to fill pog meters faster by "weight". When the pog meter is filled, that user receives a digipog. Teachers can also award digipogs directly to students in their student card on the control panel.

## Transferring
When digipogs are transferred between users, Formbar takes a 5% cut of the transfer. This is to control artificial inflation.

As an added layer of security, and for physical implementations, you will need the digipog PIN number of the user sending the pogs. This can be found and reset in the user's profile page.

# Digipog Implementation Tutorials
Below are brief tutorials on how to build an application that transfers digipogs with Formbar's HTTP API or WS API.


## Socket
### Node.JS:
If you want to verify the transaction, you will need your webtoken certificate public key. You can get this buy going to `/certs`
```javascript
const jwt = require('jsonwebtoken');
// Get your public key from /certs
const PUBLIC_KEY = `<cert here>`; 
```
Use it to verify and decrypt the information when the transferResponse is received:
```javascript
socket.on("transferResponse", (response) => {
    const verifiedResponse = jwt.verify(response, PUBLIC_KEY, { algorithms: ['RS256'] });
    console.log("Transfer Response:", verifiedResponse);
});
```
Set up your socket.io to talk to the instance of Formbar you want to use, and provide your API key. API keys can be found in `/profile`
```javascript
const io = require('socket.io-client');
// Replace this address with the address of the Formbar you want to use.
const socket = io("https://formbeta.yorktechapps.com/", {
    extraHeaders: {
        api: "<API KEY HERE>"
    }
});
```

You will need to get all of the data you need to do the transaction. In this case, `from` and `to` are the ID numbers of the users. You can get these from each user's `/profile`. The `amount` is the number of digipogs, but remember, a percent of these will be removed as the transaction happens. `reason` is a string to be read by humans that explains why it was transferred. Finally. `pin` is the pin of the sender. You can find this in their `/profile`.

```javascript
// Example Data Object
const data = {
    from: 1,
    to: 2,
    amount: 10,
    reason: "test",
    pin: 1234 // not a string!
}
```
Once you have connected successfully, send the transfer.
```javascript
socket.on("connect", () => {
    console.log("Connected to server");
    socket.emit("transferDigipogs", data);
});
```
Complete example:
```javascript
// For verifying transaction
const jwt = require('jsonwebtoken');
// Get your public key from /certs
const PUBLIC_KEY = `<cert here>`; 

//Connect to Formbar WS API
const io = require('socket.io-client');
// Replace this address with the address of the Formbar you want to use.
const socket = io("https://formbeta.yorktechapps.com/", {
    extraHeaders: {
        api: "<API KEY HERE>"
    }
});

// Example Data Object
const data = {
    from: 1,
    to: 97,
    amount: 10,
    reason: "test",
    pin: 6969
}

// Wait for successful connection
socket.on("connect", () => {
    console.log("Connected to server");
    // Send the transfer
    socket.emit("transferDigipogs", data);
});

// Check the transfer and verify once it's done
socket.on("transferResponse", (response) => {
    const verifiedResponse = jwt.verify(response, PUBLIC_KEY, { algorithms: ['RS256'] });
    console.log("Transfer Response:", verifiedResponse);
});
```

## HTTP
### Node.JS:

```javascript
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