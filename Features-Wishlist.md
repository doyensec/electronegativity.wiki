## Features Wishlist
Proposals of new features and/or ideas on Electronegativity:

* Find a way to detect the Electron's version from a packaged application missing the `package.json` file. This would be an atomic check like the already existing [ElectronVersionJSONCheck.js](https://github.com/doyensec/electronegativity/blob/master/src/finder/checks/ElectronVersionJSONCheck.js), working with [AvailableSecurityFixesGlobalCheck.js](https://github.com/doyensec/electronegativity/blob/master/src/finder/checks/GlobalChecks/AvailableSecurityFixesGlobalCheck.js) to detect available security patches;
* Implement [eslint-scope](https://github.com/eslint/eslint-scope) to make variable scoping working with TypeScript sources (see [this comment on #40](https://github.com/doyensec/electronegativity/pull/40#discussion_r274142173));
* Introduce a global check to detect `HTTPResourcesJS/HTML` + `nodeIntegration` / `sandbox`;
* Introduce a global check to check if `sandbox` is enabled along with `nodeIntegration`;
* Introduce a flag to print only the relative path of the files' findings (e.g. `--code-review`);

* Everything else labeled as "Enhancement" on the Github issues list;