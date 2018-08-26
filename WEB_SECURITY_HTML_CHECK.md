## WEB_SECURITY_HTML_CHECK - Do not use disablewebsecurity
This flag gives access to the underline `disablewebsecurity` Chromium option. When this attribute is present, the guest page will have web security disabled. For instance, Same-Origin Policy will not be enforced.

Please note that the Same-Origin Policy is actually not strictly enforced by the current implementation of Electron, due to a design flaw. As a result, this option is practically irrelevant at the moment. Apart from this, disabling web security will impact the application on future Electron releases, in which SOP will be supposedly enforced.

At the time of writing this document, even with web security enabled, remote pages can still inject JavaScript in a different domain using one of the following tricks:

#1 - SOP bypass using window.location
```js
win = window.open("https://doyensec.com");
win.location = "javascript:alert(document.domain)";
```
#2 - SOP bypass using BrowserWindowProxy eval
```js
win = window.open("https://doyensec.com");
win.eval("alert(document.domain)");
```

***

### Risk
When enabled, SOP is not enforced and mixed content is allowed (e.g. an https page using JavaScript, CSS from http origins).

### Auditing
In the webPreferences of BrowserWindow, look for webSecurity:false or
webSecurity:0
```js
const mainWindow = new BrowserWindow({
    "webPreferences": {
        "webSecurity": false
    }
});
```
In the webview tag, look for the `disablewebsecurity` attribute:
```xml
<webview src="https://doyensec.com/" disablewebsecurity></webview>
```

Additionally, search for the runtime flag `-—disable-web-security` in the package.json file, and within the application codebase.