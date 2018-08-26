## CONTEXT_ISOLATION_CHECK - Review the use of preload scripts 

Despite disabling nodeIntegration and enabling sandbox, preload scripts have access to Node.js APIs. When node integration is turned off, the preload script can reintroduce Node global symbols back to the global scope. Also, the current implementation of the Chromium sandbox still allows access to all underlying Electron/Node.js primitives using either the remote module or internal IPC:

#1 - Sandbox bypass in preload scripts using remote
```js
app = require('electron').remote.app
```

#2 - Sandbox bypass in preload scripts using internal Electron IPC messages
```js
const { ipcRenderer } = require('electron')
app = ipcRenderer.sendSync('ELECTRON_BROWSER_GET_BUILTIN', 'app')
```
As demonstrated in the examples above, a malicious preload script can still obtain a
reference to the application object by leveraging the remote module, which provides a
simple way to do inter-process communication (IPC) between the renderer process and
the main process. Alternatively, it is also possible to emulate the internal IPC
mechanism sending a message to the main process synchronously via ELECTRON_
internal channels. Considering the privileged access available in preload, the code of
preload scripts need to be carefully reviewed.

Additionally, it is highly recommend to leverage the experimental context isolation
feature. contextIsolation introduces JavaScript context isolation for preload scripts, as
implemented in Chrome Content Scripts. This option should be used when loading
potentially untrusted resources to ensure that the loaded content cannot tamper with
the  preload  script and any Electron APIs being used.  The preload script will still have
access to global variables, but it will use its own set of JavaScript builtins
(Array,  Object,  JSON, etc.) and will be isolated from any changes made to the global
environment by the loaded page. 

***

### Risk
Improper use of preload scripts can introduce nodeIntegration or sandbox
bypasses, in addition to other vulnerabilities.
If context isolation is not used, there is a risk that malicious code in preload
scripts could tamper JavaScript native functions that the preload script and
Electron APIs make use of.

### Auditing
Search for preload within the webPreferences of BrowserWindow. Manually
review the imported scripts.
If preload is used, make sure that webPreferences also includes
`contextIsolation: true` or `contextIsolation: 1`