## CERTIFICATE_VERIFY_PROC_CHECK & CERTIFICATE_ERROR_EVENT_CHECK - Insecure TLS Validation
When using HTTP as the transport, security is provided by Transport Layer Security  (TLS). TLS, and its predecessor SSL, are widely used on the Internet to authenticate a service to a client, and then to provide confidentiality to the channel. These two checks look for two of the most common mistakes that lead to insecure TLS validation which happens when the app voluntary opts-out of TLS certificates validation which may allow an attacker to bypass Transport Layer Security

***

### Risk
TLS validation opt-out should not be used, as it makes possible to sniff and tamper the user’s traffic.
If `nodeIntegration` is also enabled, an attacker can inject malicious JavaScript and compromise the user’s host.

### Auditing
Verify that the application does not explicitly opt-out from TLS validation.

Look for occurrences of certificate-error and setCertificateVerifyProc:
```js
app.on('certificate-error', (event, webContents, url, error, certificate, callback) => { //error in cert
    if (url === 'https://doyensec.com') {
        callback(true) //its okay, go ahead anyway
    } else {
        callback(false)
    }
})
```
Or: 

```js
win.webContents.session.setCertificateVerifyProc((request, callback) => {
    const { hostname } = request;
    if (hostname === 'doyensec.com') {
        callback(0) //success and disables certificate verification
    }
    else {
        callback(-3) //use the verification result from chromium
    }
})
```