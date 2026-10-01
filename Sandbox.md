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
- Library Instances: The public interface of every `LIBRARY` block in the same container is available by its name. See [Library Blocks](Libraries).
- `CODE`: A read-only array of all source code blocks, in the order they are assembled into the program. Each entry has:
    - `name`: The name of the block (may be empty).
    - `type`: `'solution'` (editable by the student), `'regular'` (static/read-only) or `'hidden'`.
    - `content`: The current content of the block as shown in the editor.
    - `id`, `uuid`: Identify the block.

  `this.CODE` always reflects the editor contents. To change the code for a run, use `alterCodeBeforeRun(code)`.
- `LANGUAGE`: The language of the app's code, as set in the settings: `'java'`, `'javascript'`, `'python'` or `'glsl'`.
- `this.ASSETS_URL` (v102, only via `this`): URL of the asset folder bundled with CodeBlocks, always ending in `/`. Use it instead of hard-coded paths so the script works in every installation (see [Base URL and Bundled Assets](Mounting#base-url-and-bundled-assets)):

  ```javascript
  td.css('background-image', `url(${this.ASSETS_URL}maze/wall/${pattern}.png)`)
  ```
- `sanitizeMarkup(html, { strict })`: Returns `html` with everything executable removed (scripts, `on*` handlers, `javascript:` links, iframes, forms, ...).
    - `strict: true` (default): only formatting markup survives (text styles, lists, tables, links, images, SVG, MathML, `style`/`class` attributes). Form controls, `<style>` elements, `id`s and `name`s are removed as well. The test protocol of the [testManager](Library-testManager) and the [badgeManager](Library-badgeManager) use this mode.
    - `strict: false`: also keeps form controls, `<style>` elements, `id`s and custom attributes. TEXT blocks use this mode.
- `escapeText(text)`: Escapes `text` so it is shown verbatim and never read as markup. Use it for everything that comes from the student (`txt`, `json`, parsed code) before you insert it as HTML, e.g. `` scope.find('.msg').html(`Got <b>${escapeText(txt)}</b>`) ``.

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
- `alterCodeBeforeRun(code)`: Called right before the source code is assembled and sent to the compiler (before `addArgumentsTo`). See [Altering the code before a run](#altering-the-code-before-a-run).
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
            // Use a library instance named 'chartHelper' (see Library Blocks)
            chartHelper.render(data)
        }
    },
}
```

#### Altering the code before a run

`alterCodeBeforeRun(code)` receives an array with the same entries as `this.CODE`, extended by:

- `set(content)`: Replaces the content of this block for the upcoming run.
- `reset()`: Removes a previously set replacement.
- `originalContent`: The content as stored in the editor (`content` returns the replacement, if one was set).
- `isOverridden`: `true` if `set()` was called for this entry.

The change is transient: it only affects the code of this run, and the editors and the stored question are never modified. The entries can only be changed while `alterCodeBeforeRun` is running; calling `set()` or `reset()` later (e.g. from `update`) throws an error. If several playgrounds or libraries implement the method, they receive the same entries, so later ones see the changes made by earlier ones.

Libraries can implement `alterCodeBeforeRun(code)` as well (see [call order](Libraries#call-order)).

A typical use case is enabling tests in a hidden block only if the student already wrote the method they test:

```javascript
export default {
    alterCodeBeforeRun(code) {
        const solution = code
            .filter((c) => c.type === 'solution')
            .map((c) => c.content)
            .join('\n')
        const tests = code.filter((c) => c.type === 'hidden').at(-1)

        if (!/static\s+int\s+randomColor\s*\(/.test(solution)) {
            // comment out the test, but only for this run
            tests.set(tests.content.replace('randomColorTest();', '// randomColorTest();'))
        }
    },
    update(txt, json) {},
}
```

Keep the number of lines unchanged when altering code, otherwise compiler errors are reported at the wrong line in the editor.

The [testManager](Library-testManager#enabling-and-disabling-test-code) library provides helpers that enable or disable marked test sections this way.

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

## Annotating the playground UI

Host pages can attach comments, borders and scores to elements your playground renders, matched by CSS class. Give such elements stable, unique classes and render them in `init()`/`update()`; see [Overlays](Overlays#preparing-a-playground-ui-for-element-overlays).
