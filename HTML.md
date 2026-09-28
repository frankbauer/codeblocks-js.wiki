# HTML Components

## `codeblocks` or `codeblockseditor` Container

The main container for a CodeBlock entity.

- Use `codeblocks` (or `<div codeblocks>`) for the **presentation view** (typically for learners).
- Use `codeblockseditor` (or `<div codeblockseditor>`) for the **editor view** (typically for authors).

### Container Attributes

The following attributes are supported on the main container:

- `data-compiler` (string, default: **javascript**): Select the language. Supported: `java`, `javascript`, `python`, `glsl`, `c`, `c++`, `c#`, `css`, `html`, `fortran`, `perl`, `php`, `R`.
- `data-compiler-version` (string): The compiler version.
    - **java**: `001` (Doppio), `100` (Fast), `101` (Fast + de.lgdv)
    - **javascript**: `100`, `101`, `102` (Message passing support)
    - **python**: `100` (Skulpt), `101`, `102` (Pyodide)
- `data-ui-theme` (string, default: **light**): Visual theme. `light` or `dark`.
- `data-run-code` (boolean, default: **false**): Allows users to run the code.
- `data-continuous-compilation` (boolean, default: **false**): Automatically run code on changes.
- `data-execution-timeout` (number, default: **5000**): Maximum execution time in ms.
- `data-max-characters` (number, default: **10000**): Maximum output characters displayed.
- `data-output-parser` (string, default: **data**): How to parse worker output. `auto`, `text`, `json`, `data`, `magic`.
- `data-dom-libs` (JSON string): Array of library names to load in the DOM context (e.g., `["d3", "threejs"]`).
- `data-worker-libs` (JSON string): Array of library names to load in the Worker context.
- `data-readonly` (boolean, default: **false**): Sets all code boxes to read-only.
- `data-message-passing` (boolean, default: **false**): Enables message passing between DOM and Worker.
- `data-keep-alive` (boolean, default: **false**): Keep worker alive between runs.
- `data-persistent-arguments` (boolean, default: **false**): Worker can return modified arguments.
- `data-scope-selector` (string): CSS selector to define the scope for DOM interactions.
- `src` (string): URL to a JSON export file to load the entire configuration.
- `data-question` (number): Id of the container. Used in the names of the form fields (see below). Defaults to a running number.
- `data-field-names` (string, default: **array**): How the form fields are named. `array` or `flat` (see below).

### Form Fields

Every code block renders a hidden `textarea` holding its content, so the code is submitted with a
surrounding `<form>` (in the editor also the block options and settings). Nothing in CodeBlocks reads
these fields, they only exist for the page that processes the form.

The names are built from `data-question` (`<id>`) and the index of the block (`<nr>`):

| Field                        | `data-field-names="array"` | `data-field-names="flat"` |
| ---------------------------- | -------------------------- | ------------------------- |
| block content                | `block[<id>][<nr>]`        | `block_<id>_<nr>`         |
| initial content (editor)     | `alt_block[<id>][<nr>]`    | `alt_block_<id>_<nr>`     |
| block options (editor)       | `block_options[<id>][<nr>]`| `block_options_<id>_<nr>` |
| container settings (editor)  | `block_settings[<id>]`     | `block_settings_<id>`     |

PHP parses the `array` names into nested arrays (`$_POST['block'][<id>][<nr>]`), which is what a page
that stores the blocks expects (e.g. the ILIAS assCodeQuestion plugin). Use `flat` when the blocks are
only displayed and the surrounding form is processed by code that expects every posted value to be a
string. For example, the ILIAS STACK question passes every posted value to a string function and fails
on nested arrays when a code block is shown on the same page.

### Randomizer Attributes

- `data-randomizer-active` (boolean): Enable randomizer.
- `data-randomizer-preview-index` (number): Default set index to show.
- `data-randomizer-known-tags` (JSON string): Array of used tags.
- `data-randomizer-sets` (JSON string): Array of tag-value mapping objects.

---

## Sub-Elements (Blocks)

The container can contain multiple block elements. Each block can be defined by its tag name or by using the `as` attribute.

### Common Block Attributes

All blocks support these attributes:

- `data-name` (string): Name of the block (useful for Libraries and Data blocks).
- `data-expanded` (boolean, default: **true**): Whether the block is initially expanded.

### `BLOCK`

A standard code block.

- Attributes:
    - `data-readonly` (boolean): Make this specific block read-only.
    - `data-static` (boolean): Static code block (not part of the editable solution).
    - `data-hidden` (boolean): Hidden from the user but included in execution.
    - `data-visible-lines` (number or "auto"): Number of lines to show in the editor.
    - `data-no-content` (boolean, default: **false**): If true, the block's content is cleared in presentation mode (useful for providing empty tasks). If `data-alternative-content` is also set, it will be used as the starting content instead.
    - `data-alternative-content` (string): Content to show when `data-no-content` is active.
- Content: The source code.
- Inner tags: Can use `<CODE>` and `<ALTERNATIVE>` tags for more structure.

### `PLAYGROUND`

A DOM execution block (Canvas).

- Attributes:
    - `data-version` (string): Script version (e.g., `101`, `102`).
    - `data-width` (string): Width of the playground (e.g., `100%`).
    - `data-height` (string): Height of the playground (e.g., `400px`).
    - `data-align` (string): Alignment (`left`, `center`, `right`).
    - `data-code-expanded` (string): Initial code editor state (`tiny`, `auto`, `large`).
    - `data-should-autoreset` (boolean): Reset playground state before each run.
    - `data-should-reload-resources` (boolean): Re-fetch all resources before each run.
    - `data-generate-template` (boolean, default: **true**): Generate a base template if empty.
- Content: JavaScript code that interacts with the DOM.

### `LIBRARY`

A reusable JavaScript module available to other blocks.

- Attributes:
    - `data-name` (string, **required** for custom libraries): The name under which the library is available.
    - `data-embedded-library` (string): Use a [built-in library](Libraries#built-in-libraries) (`objectManager`, `domManager`, `canvasManager`, `badgeManager`, `testManager`) instead of the block content. The library is then published under this id and `data-name` is ignored.
    - `data-version` (string): Script version.
    - `data-code-expanded` (string): Initial code editor state (`tiny`, `auto`, `large`).
- Content: JavaScript code exporting a module. See [Library Blocks](Libraries) for how to write one.

### `DATA`

A block to store static data (JSON/Text) accessible in code.

- Attributes:
    - `data-name` (string, **required**): Key name for the data.
    - `data-code-expanded` (string): Initial code editor state (`tiny`, `auto`, `large`).
- Content: The data content.

### `TEXT`

A rich-text block, rendered as-is in presentation mode and edited via a raw HTML
source editor with a live preview in edit mode.

- Attributes:
    - `data-layout` (string, default: **`auto`**): Arrangement of the source editor and
      the preview while editing this block.
        - `auto`: Side by side once there is enough width, stacked otherwise (the
          previous, and still default, behaviour).
        - `vertical`: Always side by side.
        - `horizontal`: Always stacked top/bottom.
- Content: The (HTML) text content.

---

## Icons in HTML content

Anywhere you author HTML — a `TEXT` block, a `LIBRARY`'s rendered UI, output written
by a `PLAYGROUND` — you can show an icon with:

```html
<cb-icon>circle-check</cb-icon>
```

Browse available names at **[lucide.dev/icons](https://lucide.dev/icons)** and use the
kebab-case name shown there (e.g. `circle-check`, `triangle-alert`, `star`). Icons are
bundled with codeblocks-js itself, so this works everywhere this plugin runs — no
external font or stylesheet required, unlike icon-font markup (e.g.
`<i class="material-icons">check</i>`), which only renders where that font happens to
already be loaded.

`<cb-icon>` is a real HTML element, so it takes normal attributes just like `<i>` did:

```html
<cb-icon style="color:red; font-size:20px">circle-x</cb-icon>
<cb-icon class="my-warning-icon">triangle-alert</cb-icon>
```

The icon inherits text color (`currentColor`) and scales with font size (`1em`) unless
overridden. It also renders correctly no matter how the markup reaches the page —
written directly in a TEXT block, injected later via `this.scope.find(...).html(...)`,
or built up as a string in a `LIBRARY`'s `this.libraryElement.html(...)` call.
