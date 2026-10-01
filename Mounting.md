# Mounting CodeBlocks

To use CodeBlocks on your page, you need to include the library and then mount the elements. By default, the library automatically finds and mounts all elements with the `codeblocks` or `codeblockseditor` attribute on page load.

## Automatic Mounting

Include the library's CSS in your `<head>` and the JavaScript at the end of your `<body>`:

```html
<head>
    <!-- Include CodeBlocks CSS -->
    <link rel="stylesheet" href="path/to/codeblocks.css" />
</head>
<body>
    ...
    <!-- Include CodeBlocks JS -->
    <script src="path/to/codeblocks.umd.js"></script>
</body>
```

The library will automatically call `codeblocks.loadAndMount()` when loaded.

## Base URL and Bundled Assets

CodeBlocks loads its runtime files (compilers, `js/three.js`, `js/chart.js`, …) relative to a base URL. Set it with a meta tag; the value must end with `/`:

```html
<meta name="codeblocks-baseurl" content="/" />
```

The images, sprites and scenes shipped with CodeBlocks live in the `assets/` folder below that base URL (`public/assets/` in the repository). Where that folder ends up depends on the installation:

| Environment     | `codeblocks-baseurl`                                                                   | Asset folder                       |
| --------------- | -------------------------------------------------------------------------------------- | ---------------------------------- |
| Demo / lernwerk | `/`                                                                                    | `/assets/`                         |
| ILIAS plugin    | `./Customizing/global/plugins/Modules/TestQuestionPool/Questions/assCodeQuestion/codeblocks/<version>/` | `<codeblocks-baseurl>assets/` |

So that content works everywhere, do not hard-code the asset folder. Instead, start the URL with the placeholder **`@assets/`**. It is replaced with `<codeblocks-baseurl>assets/`:

```java
// loads /assets/floatingworld/Player1.png in the demo and
// .../assCodeQuestion/codeblocks/<version>/assets/floatingworld/Player1.png in ILIAS
Image player = new Image("@assets/floatingworld/Player1.png");
```

The placeholder is only recognized at the very start of the URL (exactly `@assets/`). It is resolved by the [canvasManager](Library-canvasManager) for `Image` sources. [Playground scripts](Sandbox) (v102) and your own [libraries](Libraries#properties-available-via-this) get the asset folder as `this.ASSETS_URL`, so they can build URLs directly (`` `${this.ASSETS_URL}maze/wall/0101.png` ``) or resolve `@assets/` URLs they receive.

## Manual Mounting

If you add content dynamically (e.g., via AJAX), you can manually trigger mounting:

```javascript
// Mount all codeblocks in the entire document
codeblocks.loadAndMount()

// Mount codeblocks within a specific element
const container = document.getElementById('my-container')
codeblocks.mountInElement(container)

// Load settings from a remote JSON and then mount
codeblocks.loadAndMountInElement(container)
```

## Loading from Remote Source

You can also define a codeblock by just providing a `src` attribute pointing to a JSON export:

```html
<div codeblocks src="path/to/export.json"></div>
```

The library will fetch the JSON, populate the element, and mount it.

# Lifecycle Events

The library dispatches custom events to the `window` object to allow you to react to the initialization and mounting process.

- `codeblocks:ready`: Dispatched when the `window.codeblocks` object has been initialized and is ready to be used.
- `codeblocks:mounted`: Dispatched after the initial `codeblocks.loadAndMount()` call has finished and all elements found on page load are fully mounted.

Example usage:

```javascript
window.addEventListener('codeblocks:ready', (event) => {
    console.log('CodeBlocks API is available:', event.detail)
})

window.addEventListener('codeblocks:mounted', (event) => {
    console.log('Initial mounting completed!')
})
```

To annotate a mounted app (e.g. grading comments, highlights and scores), wait for `codeblocks:mounted` and call `codeblocks.setOverlay(...)`; see [Overlays](Overlays).
