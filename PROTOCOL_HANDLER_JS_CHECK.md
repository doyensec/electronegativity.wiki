## PROTOCOL_HANDLER_JS_CHECK - Review the use of custom protocol handlers 

Electron allows to define custom protocol handlers so that the application can use deep linking to exercise specific features. Since external protocol handlers can be triggered by arbitrary origins, it is important to evaluate how they are implemented and whether user-supplied parameters can lead to security vulnerabilities (e.g. injection flaws). 

***

### Risk
The use of custom protocol handlers opens the application to vulnerabilities triggered by users clicking on custom links or arbitrary origins forcing the navigation to crafted links.

### Auditing
To register a custom protocol handler, it is necessary to use one of the
following functions:

* setAsDefaultProtocolClient
* registerStandardSchemes
* registerServiceWorkerSchemes
* registerFileProtocol
* registerHttpProtocol
* registerStringProtocol
* registerBufferProtocol
* registerStreamProtocol

Our check searches for those occurrences. Users are required to manually review the implementation of each of them.

### References
* https://electronjs.org/docs/all#appsetasdefaultprotocolclientprotocol-path-args
* https://electronjs.org/docs/all#protocolregisterstandardschemesschemes-options
* https://electronjs.org/docs/all#protocolregisterserviceworkerschemesschemes
* https://electronjs.org/docs/all#protocolregisterfileprotocolscheme-handler-completion
* https://electronjs.org/docs/all#protocolregisterstringprotocolscheme-handler-completion
* https://electronjs.org/docs/all#protocolregisterhttpprotocolscheme-handler-completion
* https://electronjs.org/docs/all#protocolregisterstreamprotocolscheme-handler-completion
* https://electronjs.org/docs/all#protocolregisterbufferprotocolscheme-handler-completion