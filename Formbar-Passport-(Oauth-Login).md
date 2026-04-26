# Uses
Formbar allows you to use Formbar accounts to log in to your application. This page used to describe the legacy `/oauth?redirectURL=...` token flow. The current codebase exposes OAuth-style app registration and authorization-code endpoints under `/api/v1`.

The current flow is:

1. Register your third-party app with Formbar.
2. Send the user through the Formbar authorization-code endpoint with your registered client ID and redirect URI.
3. Exchange the returned code for an access token and refresh token.
4. Use the access token as `Authorization: Bearer <token>` when calling Formbar APIs or connecting sockets.

For the full generated endpoint schemas, open `/docs` on the Formbar server.

## Add to your Program

### Overview
You will need to:

* Register an app with Formbar and store its `apiKey` and `apiSecret`.
* Choose one or more redirect URIs.
* Create a login route in your app that starts the authorization request.
* Create a callback route that exchanges `code` for tokens.
* Store the resulting tokens in your app session.
* Refresh tokens when the access token expires.

### Installing Packages
To install in a Node application:

```bash
npm i express express-session
```

To import:

```JS
const express = require('express');
const session = require('express-session');
const crypto = require('crypto');
```

### Registering an App

Registering an app requires an authenticated Formbar user. The response includes a plaintext `apiSecret` shown only once.

```JS
const FORMBAR_URL = 'http://localhost:420';
const ACCESS_TOKEN = '<Formbar user access token>';

const appRegistration = await fetch(`${FORMBAR_URL}/api/v1/apps/register`, {
    method: 'POST',
    headers: {
        Authorization: `Bearer ${ACCESS_TOKEN}`,
        'Content-Type': 'application/json'
    },
    body: JSON.stringify({
        name: 'Example App',
        description: 'Logs users in with Formbar',
        redirectUris: ['http://localhost:3000/login/callback']
    })
}).then((res) => res.json());

console.log(appRegistration.data);
// { appId, apiKey, apiSecret }
```

Use `apiKey` as the OAuth `client_id` and `apiSecret` as the `client_secret`.

### Authentication and Redirect URL

```JS
const FORMBAR_URL = 'http://localhost:420';
const CLIENT_ID = '<app apiKey>';
const CLIENT_SECRET = '<app apiSecret>';
const REDIRECT_URI = 'http://localhost:3000/login/callback';
```

The redirect URI must be one of the URIs registered for your app.

### Session Middleware

```JS
app.use(session({
    secret: process.env.SESSION_SECRET || 'replace-this-secret',
    resave: false,
    saveUninitialized: false
}));
```

### Authentication Function

```JS
function isAuthenticated(req, res, next) {
    if (req.session.tokens?.access_token) {
        return next();
    }

    res.redirect('/login');
}
```

## OAuth Flow

### Start Login

The current `/api/v1/oauth/authorize` endpoint requires the user to already be authenticated to Formbar through a bearer token/API context. If your app is using direct email/password login first, obtain a user access token from `/api/v1/auth/login`, then pass that token in the authorization request.

```JS
app.get('/login', async (req, res, next) => {
    try {
        const state = crypto.randomBytes(16).toString('hex');
        req.session.oauthState = state;

        // In a browser app, collect these credentials in your own login form
        // or replace this with an access token you already have for the user.
        const login = await fetch(`${FORMBAR_URL}/api/v1/auth/login`, {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify({
                email: req.query.email,
                password: req.query.password
            })
        }).then((response) => response.json());

        const userAccessToken = login.data.accessToken;
        const params = new URLSearchParams({
            response_type: 'code',
            client_id: CLIENT_ID,
            redirect_uri: REDIRECT_URI,
            scope: 'profile',
            state
        });

        const authorize = await fetch(`${FORMBAR_URL}/api/v1/oauth/authorize?${params}`, {
            headers: { Authorization: `Bearer ${userAccessToken}` },
            redirect: 'manual'
        });

        res.redirect(authorize.headers.get('location'));
    } catch (error) {
        next(error);
    }
});
```

### Callback Route

```JS
app.get('/login/callback', async (req, res, next) => {
    try {
        if (req.query.state !== req.session.oauthState) {
            return res.status(400).send('Invalid OAuth state');
        }

        const tokenResponse = await fetch(`${FORMBAR_URL}/api/v1/oauth/token`, {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify({
                grant_type: 'authorization_code',
                code: req.query.code,
                redirect_uri: REDIRECT_URI,
                client_id: CLIENT_ID,
                client_secret: CLIENT_SECRET
            })
        }).then((response) => response.json());

        req.session.tokens = tokenResponse.data;
        res.redirect('/');
    } catch (error) {
        next(error);
    }
});
```

### Refreshing Tokens

Access tokens currently expire after 15 minutes. Refresh tokens are rotated.

```JS
async function refreshTokens(refreshToken) {
    const response = await fetch(`${FORMBAR_URL}/api/v1/oauth/token`, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({
            grant_type: 'refresh_token',
            refresh_token: refreshToken
        })
    });

    const result = await response.json();
    return result.data;
}
```

### Revoking Tokens

```JS
await fetch(`${FORMBAR_URL}/api/v1/oauth/revoke`, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({
        token: req.session.tokens.refresh_token
    })
});
```

## Example NodeJS Application

```JS
const express = require('express');
const session = require('express-session');
const crypto = require('crypto');

const app = express();
const FORMBAR_URL = 'http://localhost:420';
const CLIENT_ID = process.env.FORMBAR_CLIENT_ID;
const CLIENT_SECRET = process.env.FORMBAR_CLIENT_SECRET;
const REDIRECT_URI = 'http://localhost:3000/login/callback';

app.use(express.urlencoded({ extended: true }));
app.use(express.json());
app.use(session({
    secret: process.env.SESSION_SECRET || 'replace-this-secret',
    resave: false,
    saveUninitialized: false
}));

function isAuthenticated(req, res, next) {
    if (req.session.tokens?.access_token) return next();
    res.redirect('/login-form');
}

app.get('/', isAuthenticated, async (req, res) => {
    const me = await fetch(`${FORMBAR_URL}/api/v1/user/me`, {
        headers: {
            Authorization: `Bearer ${req.session.tokens.access_token}`
        }
    }).then((response) => response.json());

    res.json(me.data);
});

app.get('/login-form', (req, res) => {
    res.send(`
        <form method="post" action="/login">
            <input name="email" type="email" placeholder="Formbar email" />
            <input name="password" type="password" placeholder="Password" />
            <button type="submit">Login with Formbar</button>
        </form>
    `);
});

app.post('/login', async (req, res, next) => {
    try {
        const state = crypto.randomBytes(16).toString('hex');
        req.session.oauthState = state;

        const login = await fetch(`${FORMBAR_URL}/api/v1/auth/login`, {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify({
                email: req.body.email,
                password: req.body.password
            })
        }).then((response) => response.json());

        const params = new URLSearchParams({
            response_type: 'code',
            client_id: CLIENT_ID,
            redirect_uri: REDIRECT_URI,
            scope: 'profile',
            state
        });

        const authorize = await fetch(`${FORMBAR_URL}/api/v1/oauth/authorize?${params}`, {
            headers: { Authorization: `Bearer ${login.data.accessToken}` },
            redirect: 'manual'
        });

        res.redirect(authorize.headers.get('location'));
    } catch (error) {
        next(error);
    }
});

app.get('/login/callback', async (req, res, next) => {
    try {
        if (req.query.state !== req.session.oauthState) {
            return res.status(400).send('Invalid OAuth state');
        }

        const tokenResponse = await fetch(`${FORMBAR_URL}/api/v1/oauth/token`, {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify({
                grant_type: 'authorization_code',
                code: req.query.code,
                redirect_uri: REDIRECT_URI,
                client_id: CLIENT_ID,
                client_secret: CLIENT_SECRET
            })
        }).then((response) => response.json());

        req.session.tokens = tokenResponse.data;
        res.redirect('/');
    } catch (error) {
        next(error);
    }
});

app.listen(3000);
```

## Verifying Formbar Tokens

Formbar signs JWTs with RS256. Public certificate data is available from:

```text
GET /api/v1/certs
```

For most integrations, you can also call `/api/v1/user/me` with the bearer token and let Formbar validate the token for you.
