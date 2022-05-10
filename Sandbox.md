# Script-Version 2.0

This is the last Script version that does not run Sandboxed and thus has unrestricted access to the DOM and all global javascript.
## Methods
* `init(canvasElement: JQuery<HTMLElement>, outputElement: JQuery<HTMLElement>, scope: JQuery<HTMLElement>, runner: () => void): void`
Called when the Sandbox Object is ready to be initialized. At this point all Layout processes on the pages DOM have finished (MathJax processing, Tag-Replacement...), all libraries were loaded and all Resources fetched.
  * `canvasElement`: A JQuery Reference to the DOM-Element that contains the canvas for this Sandbox
  * `outputElement `: A JQuery Reference to the DOM-Element that the Run Button and the Result-Output of the Program 
  * `scope`: A JQuery Reference to the DOM-Element that contains all Elements belonging to this Question
  * `runner`: An Object that gives you direct access to the run-Button of the page. This allows you programmatically run the code. 

* `update(txt: string, json: object | undefined, canvasElement: JQuery<HTMLElement>, outputElement: JQuery<HTMLElement>): string | undefined`
  Called when the Code was executed and the final results should get presented.
  * `txt`: The plain text results of the code execution. i.e. what the program was writing to stdout or the console.
  * `json`: The json-results of the code execution. If the json parsing fails, the optional method `onParseError ` is called. Depending on the Output Handling of the code, this object is derived differently:
    * **Text+JSON**: Everything that was printed to stdout/console before the magic String `\n\n<JSON>\n` is considered plain text and written to the `txt`-argument, everything after that string is parsed into the json object.
    * **Text+Data**: The special API-Method `CodeBlocks.postResult(data)` needs to be called from the Program to define the json-Data
    * **JSON-Only**: The complete output is parsed into a json-object
    * **Automatic**: If `CodeBlocks.postResult(data)` was called, that data is used. If the magic string `\n\n<JSON>\n` is present the output is processed as **Text+JSON**. Otherwise the enigine will try to parse the output as json-object. If it succeeds, the output is processed as **JSON-Only**. Otherwise **Text-Only** is assumed.
  * `canvasElement`: A JQuery Reference to the DOM-Element that contains the canvas for this Sandbox
  * `outputElement `: A JQuery Reference to the DOM-Element that the Run Button and the Result-Output of the Program 

## Optional Methods
* `setupDOM(canvasElement: JQuery<HTMLElement>, outputElement: JQuery<HTMLElement> | undefined, scope: JQuery<HTMLElement>): void`
  * `canvasElement`: A JQuery Reference to the DOM-Element that contains the canvas for this Sandbox
  * `outputElement `: A JQuery Reference to the DOM-Element that the Run Button and the Result-Output of the Program 
  * `scope`: A JQuery Reference to the DOM-Element that contains all Elements belonging to this Question
* `getResources(): IResourceInfo[]`
* `reset(canvasElement: JQuery<HTMLElement>): void`
* `onParseError(initialOutput: string, parseError: string): void`
* `onMessage(cmd: string, data: any): void`
* `addArgumentsTo(args: object | string[]): void`
* `beforeStart(): void`
* `whenFinished(args: string[] | object, resultData?: object | any[]): void`

## Fields
* `RESOURCES: any[]` - Content of the fetched resources specified by `getResources`
* `DATA: any[]` - Content of the resources defined by Data Blocks

## Livecycle
### Page Load
* Page Loads 
* Page Highlighting and Text-Replacements are **started** but not yet finished)
* DOM-Libraries begin to download
* `this.DATA` is populated from Data-Blocks
* `setupDOM` is called
* Libraries are loaded
* Page Highlighting and Text-Replacement **finished**
* `getResources` is called  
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

