# Library Blocks

A `LIBRARY` block holds reusable DOM-Code. Where a [Playground](Sandbox) is the one script that reacts to a run, a library bundles functionality (an API, a piece of UI, a message handler) that playgrounds and other libraries can use. codeblocks-js ships a few [built-in libraries](#built-in-libraries). You can also write your own.

Libraries require a **Version 3 (v102)** playground in the same codeblocks element. The playground drives the library lifecycle: without one, library code never runs.

## Defining a library

A library is a JavaScript module whose default export is an object literal, just like a v102 playground:

```javascript
export default {
    count: 0,

    create(context) {
        // Return the public interface. Everyone else sees only this object.
        return {
            increment: () => ++this.count,
            get: () => this.count,
        }
    },

    reset() {
        this.count = 0
    },
}
```

- **Name:** the block name (`data-name` in HTML, `name` in JSON) is the name the library is published under. It must be a valid JavaScript identifier, because playgrounds use it as a variable (`counter.increment()`).
- **HTML:** use a `<LIBRARY data-name="counter">` tag (see [HTML Components](HTML#library)).
- **Editor/JSON:** add a *Library* block. Its *Library source* setting picks either *Custom* (your own code) or one of the [built-in libraries](#built-in-libraries).

A built-in library is always published under its id (e.g. `objectManager`), whatever the block is called.

## `create(context)`

`create` builds the library's **public interface**. That is the object other code can use.

- **When:** `create` runs every time the playground fully reinitializes, e.g. when the page loads or the block configuration changes. It does *not* run before every execution. Use `reset()`/`beforeStart()` for per-run state.
- **Order:** all libraries are created in block order (top to bottom), before any lifecycle method runs.
- **`context`:** an object keyed by name that contains:
    - every `DATA` block (the parsed content),
    - the public interface of every library **above** this one.

  Libraries further down are not in `context` yet. If your library depends on another one, it must come after it in the block list.
- **Return value:** whatever `create` returns is published under the library name. It is added to `context` for the libraries that follow and to the playground sandbox. If `create` returns `undefined`, nothing is published. The lifecycle methods still run.
- **`this`:** inside `create` (and all other methods), `this` is the library object itself. Keep private state and helpers there, and return only what others should call.

Two practical rules:

1. Write the public functions as arrow functions *inside* `create` (`increment: () => ++this.count`). They capture the library's `this`. If you only return a reference to a method (`increment: this.increment`), `this` is lost when someone else calls it.
2. Do not use arrow functions as top-level properties of the exported object (`foo: () => this.bar()`). At that level, `this` is not the library object.

## Properties available via `this`

| Property        | Available in           | Description                                                                                                                               |
| --------------- | ---------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| `libraryElement` | `create` and later     | A JQuery element that belongs to this library block. Render your own UI here. It is replaced by a fresh, empty element on every reinit, so `setupDOM()` never adds its UI twice. |
| `DATA`          | `create` and later     | Parsed content of all `DATA` blocks, keyed by block name.                                                                                  |
| `CODE`          | `create` and later     | Read-only list of the source code blocks. See [`this.CODE`](Sandbox#properties-available-via-this-or-directly-in-scope).                   |
| `LANGUAGE`      | `create` and later     | The language of the app's code (`'java'`, `'javascript'`, `'python'`, `'glsl'`).                                                            |
| `ASSETS_URL`    | `create` and later     | URL of the bundled asset folder, always ending in `/` (`<codeblocks-baseurl>assets/`). Use it to resolve URLs with the `@assets/` placeholder, see [Base URL and Bundled Assets](Mounting#base-url-and-bundled-assets). |
| `canvasElement` | `setupDOM` and later   | The playground's canvas element (JQuery).                                                                                                 |
| `outputElement` | `setupDOM` and later   | The element that displays the text output (JQuery).                                                                                       |
| `scope`         | `setupDOM` and later   | The `SmartScope` of the codeblocks element.                                                                                                |
| `runner`        | `init` and later       | Execution controller. `this.runner.postMessage(cmd, data)` sends a message to the worker (requires `data-message-passing`).               |

`canvasElement`, `outputElement`, `scope` and `runner` belong to the playground and are injected before each lifecycle call. Do not rely on them inside `create`.

### Resolving `@assets/` URLs

If your library loads files from URLs it gets from the worker or from `DATA` blocks, resolve the `@assets/` placeholder the same way the built-in libraries do:

```javascript
export default {
    resolve(url) {
        return url.startsWith('@assets/') ? this.ASSETS_URL + url.substring('@assets/'.length) : url
    },
    create(context) {
        return {
            load: (url) => fetch(this.resolve(url)),
        }
    },
}
```

## Lifecycle methods

A library can implement the same lifecycle methods as a [v102 playground](Sandbox#methods-to-implement). They take the same arguments and are called at the same times:

`setupDOM()`, `init()`, `reset()`, `update(txt, json)`, `beforeStart()`, `whenFinished(args, resultData)`, `afterStop()`, `onMessage(cmd, data)`, `onASTAvailable(ast)`, `onParseError(initialOutput, parseError)`, `addArgumentsTo(args)`, `alterCodeBeforeRun(code)`

Differences from a playground:

- `getResources()` is not supported. A library cannot pre-fetch resources.
- The return value of `update()` is ignored. Only the playground can change the displayed output.
- `onMessage(cmd, data)` receives **every** message from the worker, including messages meant for other libraries or the playground. Ignore commands you do not handle.

### Call order

Each lifecycle event runs through the blocks in this order:

1. the libraries **above** the playground block (top to bottom),
2. the playground,
3. the libraries **below** the playground block (top to bottom).

Put a library above the playground if the playground should see its results. For example, a library that processes the output in `update()` before the playground reads it. The same order applies to `alterCodeBeforeRun(code)`: all of them receive the same entries, so later code sees the changes made by earlier code.

An exception thrown in a library method is reported as a script error. It does not stop the other blocks from being called.

## Accessing libraries

### From a playground

Inside the v102 sandbox, every published library is available as a variable with its name. You can use it directly without `this.`:

```javascript
export default {
    update(txt, json) {
        counter.increment()
        this.outputElement.append(`\nRuns so far: ${counter.get()}`)
    },
}
```

Data blocks are available the same way (see [Playground Scripting](Sandbox#properties-available-via-this-or-directly-in-scope)).

### From another library

Library code does **not** run inside the playground sandbox. Other libraries are not global variables there. Take them from `context` in `create` and keep a reference:

```javascript
export default {
    counter: null,

    create(context) {
        this.counter = context['counter'] // must be a library above this one
        if (!this.counter) {
            console.error('stats requires the counter library above it in the block list.')
            return null
        }
        return {
            summary: () => `Executed ${this.counter.get()} times`,
        }
    },

    whenFinished() {
        this.counter.increment()
    },
}
```

For an **optional** dependency, check whether it exists and fall back gracefully. The [testManager](Library-testManager) does this with the badge library.

## Rendering UI in a library

A library can show its own UI below its block through `this.libraryElement`:

```javascript
export default {
    create() {
        return {
            show: (msg) => this.libraryElement.find('.msg').text(msg),
        }
    },
    setupDOM() {
        this.libraryElement.html('<div class="msg">Nothing yet</div>')
    },
}
```

Put styles into the markup you render (e.g. a `<style>` element) so the library works on any page. Icons can be rendered with [`<cb-icon>`](HTML#icons-in-html-content).

## Built-in libraries

The built-in libraries are part of codeblocks-js itself. To use one, pick one of these:

- **Editor:** add a *Library* block and set its *Library source* to the library.
- **HTML:** `<LIBRARY data-embedded-library="objectManager"></LIBRARY>`. You don't need content or a `data-name`.
- **JSON:** set `"embeddedLibrary": "<id>"` in the block's `metadata` (see [Import & Export](ImportExport)).

The block then always uses the code shipped with the current version of codeblocks-js, and it is published under the library id. Use *Copy to custom library* to get an editable copy (named after the id).

| Library                                  | Id              | Depends on      | Purpose                                                                                       |
| ---------------------------------------- | --------------- | --------------- | --------------------------------------------------------------------------------------------- |
| [Object Manager](Library-objectManager)  | `objectManager` | –               | Keeps track of objects the worker code creates remotely in the DOM (images, layers, …).       |
| [DOM Manager](Library-domManager)        | `domManager`    | `objectManager` | Lets worker code create and style HTML layers (`Layer`) on top of the playground.             |
| [Canvas Manager](Library-canvasManager)  | `canvasManager` | `objectManager` | Gives worker code a 2D canvas, images, input events and an animation tick.                    |
| [Badge Manager](Library-badgeManager)    | `badgeManager`  | `badges` DATA block | Displays badges (achievements) and reveals them as tests pass.                          |
| [Test Manager](Library-testManager)      | `testManager`   | `badgeManager` (optional) | Renders a test protocol and toggles/inspects test code.                           |
| [Tile Map](Library-tileMap)              | `tileMap`       | `objectManager` (RPC), `canvasManager` (keys) | Pixel art tile maps with sprites and walking characters (`de.fau.tf.lgdv.tilemap`). |

Add the dependencies first. A typical setup for Java graphics applications is:

```
objectManager  →  domManager  →  canvasManager  →  PLAYGROUND
```

The Java classes that talk to these libraries (`Canvas`, `Layer`, `Image`, … in `de.fau.tf.lgdv.graphics`) need `data-message-passing` and usually `data-keep-alive` enabled. See `public/examples/canvas` for a complete configuration.

For tests with badges, use `badgeManager  →  testManager  →  PLAYGROUND`. See `public/examples/hellonewworld` for a complete configuration.

For tile maps, use `objectManager  →  canvasManager  →  tileMap  →  PLAYGROUND` (see `public/examples/tilemap-interactive`), or only `tileMap` for programs that record their commands in a `CommandBuffer` (see `public/examples/tilemap`).
