## Features Wishlist
Proposals of new features and/or ideas on Electronegativity:

* Find a way to detect the Electron's version from a packaged application missing the `package.json` file. This would be an atomic check like the already existing [ElectronVersionJSONCheck.js](https://github.com/doyensec/electronegativity/blob/master/src/finder/checks/ElectronVersionJSONCheck.js), working with [AvailableSecurityFixesGlobalCheck.js](https://github.com/doyensec/electronegativity/blob/master/src/finder/checks/GlobalChecks/AvailableSecurityFixesGlobalCheck.js) to detect available security patches;
* Implement [eslint-scope](https://github.com/eslint/eslint-scope) to make variable scoping working with TypeScript sources (see [this comment on #40](https://github.com/doyensec/electronegativity/pull/40#discussion_r274142173));
* ~Introduce a global check to detect `HTTPResourcesJS/HTML` + `nodeIntegration` / `sandbox`;~ added in [71acdd84](https://github.com/doyensec/electronegativity/commit/71acdd84c018316f5de66bdac08e48e601c4d557)
* ~Introduce a global check to check if `sandbox` is enabled along with `nodeIntegration`;~ never the case, `sandbox` disables `nodeIntegration` in every version of Electron
* ~Introduce a flag to print only the relative path of the files' findings (e.g. `--code-review`);~ *Added in v1.3.0 as `-r`*
* ~Get a beautifier option for obfuscated sources~
* Have a different table display settings like `npm audit`. This would allow us to show the description of the finding and also fix every table formatting issue!
* Improve the `CERTIFICATE_ERROR_EVENT_JS_CHECK` confidence/severity by also checking the callback true/false
* Review `setImmediate` to limit the number of `DANGEROUS_FUNCTIONS_JS_CHECK`
* Compare Electron Version with flags not explicitly set.
* Split nodeIntegrationJSCheck in 3 distinct checks: nodeIntegration, nodeIntegrationInWorker, nodeIntegrationInSubFrames.
* Design a method to group webPreferences properties by BrowserWindows
* Design a SecureSettingsGlobalCheck used to warn the auditor if the application do not use all the available webpreferences security settings in a secure way.

* Everything else labeled as "Enhancement" on the Github issues list;