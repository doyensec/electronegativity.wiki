## BLINK_FEATURES_CHECK - Do not use Chromium’s experimental features 
The experimentalFeatures, experimentalCanvasFeatures, blinkFeatures flags can be
used to enable Chromium’s features, which increase the overall attack surface for
production applications. blinkFeatures allows to selectively specify a feature of Blink
(Chromium web browser engine) to be enabled during runtime.
***

### Risk
Experimental features may introduce bugs and increase the application
attack surface.

### Auditing
Search for experimentalFeatures, experimentalCanvasFeatures flags set to
true/1 within the webPreferences of BrowserWindow or in the webview tag:
```js
mainWindow = new BrowserWindow({
    "webPreferences": {
        "experimentalCanvasFeatures": true
    }
});
```

Also, look for blinkFeatures selections:
```html
<webview src="https://doyensec.com/" blinkfeatures="PreciseMemoryInfo, CSSVariables"></webview>
```