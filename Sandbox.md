# Playground Scripting (DOM-Code)

Playground blocks allow you to write JavaScript code that runs in the context of the DOM. This is used to visualize results, create interactive charts, or manipulate page elements.

## Script Versions

### Version 3 (v102, Current, Sandboxed)

This version runs in a sandboxed environment using a `with(sandbox)` proxy. It provides clean access to system utilities and library instances.

#### Properties available via `this` (or directly in scope)

- `canvasElement`: A JQuery reference to the DOM element for this playground.
- `outputElement`: A JQuery reference to the element where text output is displayed.
- `scope`: An enhanced scope object (`SmartScope`) providing access to related elements.
- `runner`: Access to the execution controller (e.g., `runner.run()`).
- `RESOURCES`: Array/Object containing the fetched resources specified by `getResources()`.
- Data Instances: Any `DATA`block defined in the same container is available by its name
- Library Instances: Any `LIBRARY` block defined in the same container is automatically instantiated and available by its name.

#### Methods to implement

Your playground code should return an object with the following methods:

- `setupDOM()`: Called once when the DOM is ready but before execution. Use this to prepare your canvas or UI.
- `init()`: Called when the playground is initialized.
- `update(txt, json)`: Called whenever the worker code finishes execution.
    - `txt`: The raw string output from the worker.
    - `json`: Parsed JSON data from the worker (if applicable).
- `reset()`: Called before a new execution to clear previous state.
- `onASTAvailable(ast)`: Called if `data-emit-ast` is enabled and a new AST is generated.
- `onParseError(initialOutput, parseError)`: Called when JSON parsing of the worker output fails.
- `onMessage(cmd, data)`: Called when a message is received from the worker (requires `data-message-passing`).
- `beforeStart()`: Called just before the `main` method of the worker starts execution.
- `whenFinished(args, resultData)`: Called immediately after the `main` method of the worker finishes. `args` contains the (potentially modified) arguments, and `resultData` contains any data posted via `CodeBlocks.postResult`. If `keepAlive` is enabled, the worker remains active to process further messages.
- `afterStop()`: Called when the execution environment is completely shut down. This happens after `whenFinished` (if `keepAlive` is disabled), when the user manually stops the execution, or if the application crashes/times out.
- `addArgumentsTo(args)`: Use this to add custom arguments to be passed to the worker code. `args` is either an array or an object depending on the language.
- `getResources()`: Return an array of `IResourceInfo` objects (`{ uri: string, type: 'json'|'image'|'text'|'blob'|'buffer', name?: string }`) to be pre-fetched and made available in `this.RESOURCES`.

#### Example

```javascript
export default {
    setupDOM() {
        this.canvasElement.html('<canvas id="myChart"></canvas>')
    },
    update(txt, data) {
        console.log('Worker said:', txt)
        if (data) {
            // Use a library instance named 'chartHelper'
            chartHelper.render(data)
        }
    },
}
```

---

### Version 2 ( v101, Legacy, Sandboxed)

Similar to 3 but with a simpler scope resolution and no block scope properties.

#### Methods

- `init(canvasElement, outputElement, scope, runner)`
- `update(txt, json, canvasElement, outputElement)`
- `setupDOM(canvasElement, outputElement, scope)`
- `getResources()`
- `reset(canvasElement)`
- `onParseError(initialOutput, parseError)`
- `onMessage(cmd, data)`
- `addArgumentsTo(args)`
- `beforeStart()`
- `whenFinished(args, resultData)`

#### Properties

- `RESOURCES`: Array/Object containing the fetched resources specified by `getResources()`.
- `DATA`: Object containing all contents from `DATA` blocks.

---

### Script-Version 1 (Ancient, Non-Sandboxed)

This is an old version that does not run sandboxed and has unrestricted access to the global scope. It is kept for backward compatibility.

#### Methods

- `init(canvasElement, outputElement)`
- `update(txt, json, canvasElement, outputElement)`
- `reset(canvasElement)`
- `onParseError(initialOutput, parseError)`
