## BLINK_FEATURES_HTML_CHECK - Do not use Chromium’s experimental features 
The `experimentalFeatures`, `experimentalCanvasFeatures`, `blinkFeatures` flags can be used to enable Chromium’s features, which increase the overall attack surface for production applications. `blinkFeatures` allows to selectively specify a feature of Blink (Chromium web browser engine) to be enabled during runtime.

***

### Risk
Experimental features may introduce bugs and increase the application attack surface.

### Auditing
Search for occurrences of allowpopups in webview tags: 
```xml
<webview src="https://doyensec.com/" blinkfeatures="PreciseMemoryInfo,CSSVariables"></webview>
```

### References
* https://electronjs.org/docs/all#9-do-not-use-enableblinkfeatures