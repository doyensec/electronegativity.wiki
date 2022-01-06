## CERTIFICATE_ERROR_EVENT_JS_CHECK - Insecure TLS Validation
When using HTTPS as the transport, security is provided by Transport Layer Security (TLS). TLS, and its predecessor SSL, are widely used on the Internet to authenticate a service to a client, and then to provide confidentiality to the channel. This check looks for a common development error which results in insecure apps due to mistakenly opting out of X.509 certificate validation.

***

### Risk
Opting out of TLS's X.509 certificate validation makes it possible to eavesdrop on and tamper with the network communication between the user and the application.
If `nodeIntegration` is also enabled, an attacker can inject malicious JavaScript and can compromise the user’s host.

### Auditing
Verify that the application does not explicitly opt out from X.509 validation.

Look for occurrences of `certificate-error`:
```js
app.on('certificate-error', (event, webContents, url, error, certificate, callback) => { //error in cert
    if (url === 'https://doyensec.com') {
        callback(true) //its okay, go ahead anyway
    } else {
        callback(false)
    }
})
```

### References
* https://en.wikipedia.org/wiki/HTTPS
* https://letsencrypt.org/how-it-works/