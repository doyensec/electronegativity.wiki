## PERMISSION_REQUEST_HANDLER_JS_CHECK - Use setPermissionRequestHandler for untrusted origins 
When loading remote untrusted content, it is recommended to enable Session’s permissions handler,  which can be used to respond to permission requests. It is possible to access the  session  of existing pages by using the  session  property of `WebContents`, or from the session module.
```js
win = new BrowserWindow()
win.loadURL('https://doyensec.com')
ses = win.webContents.session
console.log(ses.getUserAgent())
```

Using setPermissionRequestHandler, it is possible to write custom code to limit specific permissions (e.g. openExternal) in response to events from particular origins.
```js
ses.setPermissionRequestHandler((webContents, permission, callback) => {
    if (webContents.getURL() !== 'https: //doyensec.com' && permission === 'openExternal') {
        return callback(false)
    } else {
        return callback(true)
    }
})
```
Please note that Electron’s Session object is a powerful mechanism with access to
many properties of the browser sessions, cookies, cache, proxy settings, etc. Use with
caution! 

***

### Risk
This setting can be used to limit the exploitability in applications that load remote content. Not enforcing custom checks for permission requests (media, geolocation, notifications, midiSysex, pointerLock, fullscreen,
openExternal) leaves the browser session under full control of the remote
origin.

### Auditing
Look for occurrences of `setPermissionRequestHandler`.
If used, manually evaluate the implementation and security of the custom
callback.
If not used, the application does not limit session permissions at all.