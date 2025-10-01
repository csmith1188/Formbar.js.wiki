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
```javascript
const jwt = require('jsonwebtoken');
// Example Public Key
const PUBLIC_KEY = `-----BEGIN PUBLIC KEY-----
MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEA6irbw9F8E0iupYXl8q9M
MkPvhCnoQ0mXVvD6XaM5YJSpuOPsioX7quq2eJDFk9DDmAZBS5LR/UrpcMJb3+6n
QvLyJbX0Eh9nbu/pV92XHkDdcoOq5Y0TdvvMVw27VL1B1k01vutCdSuNuSM47i5q
upR68mNMSQ7hFAgJjAuYx16hOx3owdh4E8+Br79SJqRD/z6Wu0e9TD9UAv7M7vab
zmyl8l4dn2J7mLPfGX2PGCuNVZ1IEfSIxZDFK1DOQ582ov1hOD9P4AyImDIXA3fn
UFqN9PVWnPUYeuSg+l4FXx4tYVrgShaH3EtEPDO1MWLmjkBc6gJebyYDtSpROEo1
IwIDAQAB
-----END PUBLIC KEY-----`; 

const io = require('socket.io-client');
const socket = io("http://localhost:420", {
    extraHeaders: {
        // Example API Key
        api: "a74f69ce25b8060fde0c9c24372efd846b6490b1672adf1e24253fff26d200f755ff78a6c7d420bbab577349a80d8b839b9601d8690f54002a8fe8295da814b3"
    }
});

socket.on("transferDigipogsResult", (response) => {
    const verifiedResponse = jwt.verify(response, PUBLIC_KEY, { algorithms: ['RS256'] });
    console.log("Transfer Response:", verifiedResponse);
});

// Example Data Object
const data = {
    from: 1,
    to: 2,
    amount: 1,
    reason: "test",
    pin: "122312"
}
socket.emit("transferDigipogs", data);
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