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