[chrome.runtime](https://developer.chrome.com/extensions/runtime)
 - .getBackgroundPage
 - .lastError

[chrome.storage](https://developer.chrome.com/extensions/storage)
 - .local = Storage is only kept on the local browser, it is not synced between browsers.

[chrome.tabs](https://developer.chrome.com/apps/tabs)
 - .onActivated
   - .addListener
 - .get
 - .onUpdated
   - .addListener
 - .onClicked
   - .addListener
 - .query

[chrome.pageAction](https://developer.chrome.com/extensions/pageAction)
 - .setIcon
 - .show

[chrome.commands](https://developer.chrome.com/apps/commands)
 - .onCommand
   - .addListener