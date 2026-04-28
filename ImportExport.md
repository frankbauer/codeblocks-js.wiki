# Import & Export

CodeBlocks provides a powerful way to export your configurations and import them back, either into the same page or a different one.

## Exporting
To export your CodeBlocks:
1. Open the **CodeBlocks Settings** (usually via a gear icon in editor mode).
2. Go to the **Import/Export** tab.
3. Select the blocks you want to include in the export.
4. Click **Run Export**.
5. This will download a `.codeblocks.zip` file containing a `codeblocks.json` file and all associated resources.

## Importing
To import a previously exported configuration:
1. Open the **Import/Export** dialog.
2. Select the **Import** tab.
3. Drop your `.codeblocks.zip` file or choose it via the file browser.
4. Select the blocks you want to import.
5. Choose the **Import Mode**:
    * **Append**: Add imported blocks at the end of the existing blocks.
    * **Prepend**: Add imported blocks at the beginning.
    * **Override**: Remove all current blocks and replace them with the imported ones.
6. Toggle **Include Settings** if you want to also import the container-level settings (compiler, theme, etc.).
7. Click **Run Import**.

## Using JSON or ZIP Exports directly
You can use the exported `codeblocks.json` or the `.codeblocks.zip` file directly in your HTML:

```html
<!-- Using a JSON file -->
<div codeblocks src="path/to/my-config.json"></div>

<!-- Using a ZIP export file -->
<div codeblocks src="path/to/my-config.codeblocks.zip"></div>
```

When the page loads, the library will fetch the file and automatically reconstruct all blocks inside the container.

* **For ZIP files**: The library unzips the archive client-side and reads all block contents directly from the included files.
* **For JSON files**: If a block in the JSON references a `file` but does not include `content`, the library will automatically attempt to fetch that file relative to the location of the JSON file.
