## CSP_CHECK - CSP review  
Electron apps when possible should implement a Content Security Policy (CSP) as an additional layer of protection against cross-site-scripting attacks and data injection attacks.
There are two ways to set a CSP in Electron: via the
[`webRequest.onHeadersReceived`](https://github.com/electron/electron/blob/master/docs/api/web-request.md#webrequestonheadersreceivedfilter-listener) handler or directly in the markup using a `<meta>` tag.

This check determines whether a CSP policy is set or or is missing, both via JS or HTML:

* If a CSP is detected, Electronegativity looks for weak directives using a library based on the [csp-evaluator.withgoogle.com](https://csp-evaluator.withgoogle.com) online tool.
* If no CSP is found, Electronegativity issues a warning.

## References
* https://github.com/electron/electron/blob/master/docs/tutorial/security.md#6-define-a-content-security-policy
