## LIMIT_NAVIGATION_CHECK - Detects if `on()` for 'will-navigate' and 'new-window' events is used
Creation of a new window or the navigation to a specific origin can be inspected and validated using callbacks for the `new-window` and `will-navigate` events.

These callbacks should be reviewed thoroughly to exclude potential flaws in the origin's validation mechanism.

Electron applications can limit the navigation flows by implementing a similar code snippet:
``` Javascript
win.webContents.on('will-navigate', (event, newURL) => {
  if (win.webContents.getURL() !== 'https://doyensec.com' ) {
    event.preventDefault();
  }
})
```

### References
* https://electronjs.org/docs/api/web-contents#event-will-navigate