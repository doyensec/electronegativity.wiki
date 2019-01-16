## SANDBOX_JS_CHECK - Use sandbox for untrusted origins
While nodeIntegration tackles the problem of limiting access to Node.js primitives from a remote untrusted origin, it does not mitigate security flaws introduced by Electron’s “glorified” APIs. In fact, Electron extends the default JavaScript APIs (E.g. `window.open` returns an instance of BrowserWindowProxy) which leads to a larger attack surface (as demonstrated by our recent nodeIntegration bypass bug, fixed in v1.6.8).

Instead, sandboxed renderers are supposed to expose default JavaScript APIs. We use the “supposed to” form as the current implementation (at the time of writing) is experimental and does not revert the behavior of all “glorified” APIs. If set, this option will sandbox the renderer associated with the window, making it compatible with the Chromium OS-level sandbox.

Additionally, a sandboxed renderer does not have a Node.js environment running (with the exception of preload scripts) and the renderers can only make changes to the system by delegating tasks to the main process via IPC.
While still not perfect, this option should be enabled whenever there is a need of loading untrusted content in a browser window. 

***

### Risk
Even with nodeIntegration disabled, the current implementation of Electrondoes not completely mitigate all risks introduced by loading untrusted resources. As such, it is recommended to enable sandboxing.

### Auditing
For `BrowserWindow`, sandboxing needs to be explicitly enabled:
```js
mainWindow = new BrowserWindow({
    "webPreferences": {
        "sandbox": true
    }
});
```

To enable sandboxing for all  BrowserWindow  instances, a command line argument is necessary:
```
$ electron --enable-sandbox app.js
```

Please note that programmatically adding the command line switch “enablesandbox" is not sufficient, as the code responsible for appending arguments runs after it is possible to make changes to Chromium's sandbox settings.
Electron needs to be executed from the beginning with the enable-sandbox argument.
At the time of writing, sandboxing for the webview tag is still not supported.