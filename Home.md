Welcome to the **codeblocks-js** wiki!

**codeblocks-js** is a javascript library that allows you to add executable source-code editors to your website. The written code is compiled and executed inside the browser (client-side). Your server only needs to deploy static web content.

## Concepts

There are two types of code we support:

- **Worker-Code**: We execute worker-code on a thread that separates it from the DOM. This code contains read-only code provided by the page-editor (you) and code written by visitors. It can not interact with the DOM.
- **DOM-Code**: There is a special Canvas-Element (Playground). Page-editors can use it to execute code in the context of the DOM itself. The interaction between your DOM-Code and the Worker-Code is limited. DOM-Code can supply run-Arguments to the Worker-Code (only for Worker-Code written in Javascript or Java) and receive the output-String of the Worker-Code (all languages). The language for DOM-Code is always Javascript.

## Main Features

- Editors with Syntax-Highlighting for Worker-Code (CodeMirror 6)
- Show Compiler/Run Errors for Worker-Code directly in the Editor-Windows
- Playground-Element (Canvas) for interaction with the DOM to visualize results
- Use included libraries
- D3 (Worker- and DOM-Code)
- ThreeJS (DOM-Code only)
- BrainJS (Worker- and DOM-Code)
- Execute Java, Javascript or Python in the Browser
- Blockly UI for Javascript
- Live-Code execution (run while you type)
- Randomizer for dynamic content
- Import/Export of codeblocks configurations
- Bundled icon set (`<cb-icon>`) usable in any authored HTML content

## Documentation

- [HTML Components & Attributes](HTML) - How to define CodeBlocks in your HTML.
- [Playground Scripting](Sandbox) - How to write DOM-Code for visualizations.
- [Library Blocks](Libraries) - Reusable DOM-Code, `create(context)` and the built-in libraries ([objectManager](Library-objectManager), [domManager](Library-domManager), [canvasManager](Library-canvasManager), [badgeManager](Library-badgeManager), [testManager](Library-testManager), [tileMap](Library-tileMap)).
- [Mounting](Mounting) - How to mount CodeBlocks to your page, the base URL and the `@assets/` placeholder for bundled images.
- [Overlays](Overlays) - Grading comments, highlights and scores on editors and playground UIs.
- [Import & Export](ImportExport) - How to move configurations between environments.
