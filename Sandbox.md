# Script-Version 2.0

This is the last Script version that does not run Sandboxed and thus has unrestricted access to the DOM and all global javascript.

## Livecycle
### Page Load
* Page Loads 
* Page Highlighting and Text-Replacements are **started** but not yet finished)
* DOM-Libraries begin to download
* `this.DATA` is populated from Data-Blocks
* `setupDOM` is called
* Libraries are loaded
* Page Highlighting and Text-Replacement **finished**
* `getResources` is called and  
* Resources are fetched and `this.RESOURCES` is populated with results
* `init` is called

### Code Execution
* Code was compiled successfully
* when AutoReste is `true`, the **Page Load**-sequence is run otherwise `reset` is called)
* `addArgumentsTo` is called
*  The Worker is prepared and started
*  Worked Libraries are imported
* `beforeStart` is called (only if message passing was enabled)
* main program gets executed on Worker
* `whenFinished` is called (only if message passing was enabled)
* Worker is terminated
* `update`is called with the results

## Methods