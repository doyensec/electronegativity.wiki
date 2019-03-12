## AffinityGlobalCheck - Review the use of `affinity` property 
When specified, web pages with the same affinity will run in the same renderer process. Note that due to reusing the renderer process, certain `webPreferences` options will also be shared between the web pages even when you specified different values for them.
***

### Risk
Improper use of `affinity` property can cause the unwanted share of `webPreferences` options

### Auditing
So it is suggested to use exact same `webPreferences` for web pages with the same affinity. Look for occurrences of `affinity` and check properties:

#### HTML
```html
<webview src="https://doyensec.com" webpreferences="affinity=secPrefs"></webview>
```

#### JS
```js
firstWin = new BrowserWindow({
    width: 800,
    height: 600,
    webPreferences: {
      nodeIntegration: true,
      affinity: "secPrefs"
    }
  })

  secondWin = new BrowserWindow({
    width: 800,
    height: 600,
    webPreferences: {
      nodeIntegration: false,
      affinity: "secPrefs"
    }
  })
```

### References
* https://electronjs.org/docs/all