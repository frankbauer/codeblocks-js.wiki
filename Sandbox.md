# Script-Version 2.0

This is the last Script version that does not run Sandboxed and thus has unrestricted access to the DOM and all global javascript.

## Livecycle
* Page Loads 
* Page Highlighting and Text-Replacements are **started** but not yet finished)
* DOM-Libraries begin to download
* `setupDOM` is called
* Libraries are loaded
* Page Highlighting and Text-Replacement **finished**
* `getResources` is called and  
* Resources are fetched
* `init` is called

## Methods