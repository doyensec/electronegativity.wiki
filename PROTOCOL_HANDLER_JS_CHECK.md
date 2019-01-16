## PROTOCOL_HANDLER_JS_CHECK - Review the use of custom protocol handlers 
Electron allows to define custom protocol handlers so that the application can use mobile-like deep linking to exercise specific features. An example is the fb://profile/33138223345 URI to open a specific Facebook profile. Since custom protocol handlers can be triggered by arbitrary origins, it is important to evaluate how they are
implemented and whether user-supplied parameters can lead to security vulnerabilities (e.g. injection flaws). 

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

Search for those occurrences and manually review the implementation