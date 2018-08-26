## EVAL_CHECK - Do not use insertCSS, executeJavaScript or eval with user-supplied
content 
`insertCSS`, `executeJavaScript` functions allow to inject respectively CSS and JavaScript from the main process to the renderer process. Also, `eval` allows JavaScript execution in the context of a BrowserWindowProxy. If the arguments are user-supplied, they can be leveraged to execute arbitrary content and modify the application behavior. 

***

### Risk
In a vulnerable application, a remote page could leverage these functions to subvert the flow of the application by injecting malicious CSS or JavaScript.

### Auditing
Search for occurrences of `insertCSS`, `executeJavaScript` and `eval` with user-supplied input in both `BrowserWindow`, webview tag and all other JavaScript resources.