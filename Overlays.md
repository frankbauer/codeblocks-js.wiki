# Overlays

Overlays are annotations, for example grading comments, that a host page attaches to a codeblocks app **after** it was mounted. They are display only: they are never exported, never sent to the server, and they disappear on reload.

An overlay can annotate

- **editor blocks**: highlighted ranges with comments, gutter markers (line comments) and scores per line or per range, and
- **any element inside the app**, e.g. a custom UI rendered by a playground: borders, comment bubbles and scores.

Try it locally with `npm run dev` and open `http://localhost:5173/index-overlay.html`.

## Quick start

1. **Give the blocks you want to annotate a name** (`data-name="solution"` on the block, or `name` in a JSON export). Otherwise you have to address them by their index among _all_ blocks of the app, including TEXT, DATA and PLAYGROUND blocks.
2. **Identify the app.** On pages with several codeblocks, use the host element or its `data-question` id.
3. **Wait until the app is mounted**, then call `setOverlay`:

    ```html
    <div codeblocks data-question="12" …>
        <pre as="BLOCK" data-name="solution">…</pre>
    </div>

    <script>
        window.addEventListener('codeblocks:mounted', () => {
            codeblocks.setOverlay(12, {
                blocks: {
                    solution: {
                        highlights: [{ range: '3:5-3:20', comment: 'Off-by-one', color: 'red' }],
                        scores: [{ line: 3, points: -1, text: 'Loop bound' }],
                    },
                },
            })
        })
    </script>
    ```

    `codeblocks:mounted` fires once for the elements mounted on page load. If you mount content later yourself, set the overlay after the returned promise resolves:

    ```javascript
    await codeblocks.loadAndMountInElement(container)
    codeblocks.setOverlay(container.querySelector('[codeblocks]'), overlay)
    ```

4. **To change the overlay**, call `setOverlay` again with the complete new overlay. To remove it, call `clearOverlay`.

## API

```javascript
window.addEventListener('codeblocks:mounted', () => {
    codeblocks.setOverlay(target, overlay) // → true if applied
})

codeblocks.getOverlay(target) // a copy of the current overlay
codeblocks.clearOverlay(target)
codeblocks.refreshOverlay(target) // re-apply element overlays (e.g. after async rendering)
```

`target` selects **one** app. It is

- the host element (`<div codeblocks …>`), or any element inside the app,
- the app's `uuid` attribute, or
- the question id (`data-question`).

Each call to `setOverlay` replaces the previous overlay of that app. The object is copied, so changing it afterwards has no effect; call `setOverlay` again instead. Invalid entries are skipped with a warning on the console.

## Overlay object

```javascript
codeblocks.setOverlay(document.querySelector('#question-12'), {
    blocks: {
        // key: the block's data-name, or its index among all blocks of the app ("0", "1", …)
        solution: {
            highlights: [
                {
                    range: '3:21-3:41', // or from: '3:21', to: '3:41' / from: { line: 3, column: 21 }
                    color: 'red',
                    comment: 'Off-by-one: use < instead of <=',
                    display: 'permanent', // 'hover' (default), 'permanent' or 'inline'
                    score: { points: -1.5, text: 'Off-by-one' },
                },
            ],
            gutter: [
                { line: 3, color: 'red', text: 'Loop bound wrong' },
                { line: 3, color: 'amber', text: 'Also consider for…of' }, // merged into one bubble
            ],
            scores: [
                { line: 1, points: 2, text: 'Correct signature' }, // per line
                { range: '11:13-11:30', points: 0.5, text: 'Spread used' }, // per range
            ],
        },
    },
    elements: [
        {
            selector: 'result-cell-0', // class name, '.result-cell-0' or any CSS selector
            comment: 'Should be 12',
            display: 'permanent',
            color: 'red',
            border: true,
        },
    ],
})
```

### Positions

Positions are **local to the block** and **1-based**: line 1 is the first line of that block, no matter which line number the editor shows. Columns are inclusive, so `3:21-3:41` covers characters 21 to 41 of line 3.

| Notation            | Meaning                                                      |
| ------------------- | ------------------------------------------------------------ |
| `'4:12'`            | line 4, column 12                                            |
| `'4'` or `4`        | line 4; start of the line as `from`, end of the line as `to` |
| `range: '1:6-4:12'` | from line 1 column 6 to line 4 column 12                     |
| `range: '3-5'`      | lines 3 to 5 completely                                      |
| no `to`             | until the end of the start line                              |

When the code is edited, annotations move with the code they belong to.

### Colors

The presets `red`, `amber`, `green`, `blue`, `violet` and `gray` adapt to light and dark themes. Any plain CSS color (`#3b7dd8`, `rgb(…)`) works as well. The default color is `amber`. Range scores without a color use red for negative, green for positive and gray for zero points.

### Block overlays

| Field        | Entries                                                                                                  |
| ------------ | -------------------------------------------------------------------------------------------------------- |
| `highlights` | `{ range \| from/to, color?, comment?, display?, score?, align?, id? }`                                  |
| `gutter`     | `{ line, text?, color? }`: a dot in the gutter. All markers on one line share a single bubble.           |
| `scores`     | `{ points, text?, unit?, align?, line }` or `{ points, text?, unit?, align?, range \| from/to, color? }` |

- **Hover comments** are shown when the pointer is over the range. Where ranges overlap, the bubble lists all of them, innermost first.
- **Permanent comments** are shown as a card below the last line of the range. Cards of ranges ending on the same line are stacked.
- **Inline comments** (`display: 'inline'`) are shown as a pill on the range's last line, placed like the score pills, tinted in the highlight's color, e.g. `● values[values.length] is undefined`. With a `score`, the pill shows the points followed by the comment (`+0.5P │ Use const consistently`) instead of the score's `text`. Long comments are cut off; the full text is shown on hover.
- **Scores** are pills on the line they belong to, e.g. `−1.5P │ Off-by-one`. Line scores come first, then range scores (on the last line of their range, marked with a dot in the range's color). `unit` defaults to `P`.
- **Highlights** are drawn as rounded, tinted ranges with a soft ring and glow in their color. **Overlapping ranges** nest: the outer range keeps its ring outside, nested ranges draw their ring inside, so you can still tell them apart. Hovering a pill, a card or a bubble entry emphasizes its range and dims the others.
- A score with a range is a short form for a highlight with a score and no comment.

### Pill alignment

Score and inline comment pills are placed either right after the code of the line (`'end'`, the default) or at the right edge of the editor (`'right'`). Right-aligned pills stay in view when the editor scrolls horizontally, and a long line runs underneath them.

Set it for everything, per block, or per pill. The most specific setting wins:

```javascript
codeblocks.setOverlay(12, {
    pillAlign: 'right', // all blocks
    blocks: {
        solution: {
            pillAlign: 'end', // this block
            scores: [{ line: 3, points: -1, text: 'Loop bound', align: 'right' }], // this pill
            highlights: [{ range: '5', comment: 'Nice', display: 'inline', align: 'right' }],
        },
    },
})
```

Both kinds can be on the same line: the `'end'` pills follow the code, the `'right'` pills sit at the edge.

### Element overlays

| Field       | Description                                                                                      |
| ----------- | ------------------------------------------------------------------------------------------------ |
| `selector`  | A class name (`result-cell`) or any CSS selector. Only elements **inside this app** are matched. |
| `comment`   | Text of the bubble.                                                                              |
| `display`   | `'hover'` (default) or `'permanent'`.                                                            |
| `placement` | `'top'` (default), `'right'`, `'bottom'` or `'left'`; flips automatically when there is no room. |
| `color`     | Color of the bubble and the border.                                                              |
| `border`    | `true`, a style (`'solid'`, `'dashed'`, `'dotted'`) or `{ style, width, color, radius }`.        |
| `score`     | `{ points, text?, unit? }`, shown as a pill in the bubble.                                       |

Element overlays are applied again whenever the content may have been re-rendered: after the page is initialized, after the libraries are initialized, and after a run has finished and the playground's `update()` has been called. If your script renders later (e.g. after an animation), call `codeblocks.refreshOverlay(target)`.

If several overlays match the same element, the first border is drawn as an outline and the others as rings around it. Their comments are combined into one bubble.

### Preparing a playground UI for element overlays

When you write a playground (or library) that should be annotated later:

- Give every element that can be commented on a **stable, unique class**, e.g. `result-cell-0`, `result-cell-1`. Classes only have to be unique inside one app. Prefer them over ids: ids must be unique on the whole page, and sanitized markup may drop them.
- Render the elements in `init()` and/or `update()`. Overlays are re-applied after both, so elements that are replaced on every run get their borders and bubbles again.
- If you render asynchronously (timers, animations, `requestAnimationFrame`, fetched data), call `codeblocks.refreshOverlay(target)` after the elements are in place, or ask the host page to do so.
- Bubbles are placed outside the playground, so the playground's `overflow: hidden` does not cut them off. They are hidden while their element is scrolled out of view.

### Several apps on one page

On pages with several codeblocks (e.g. an ILIAS test), every overlay belongs to the app you pass as `target`. Selectors are only resolved inside that app's root element, so identical class names in other apps on the same page are never touched.

## Compiler errors and warnings

Errors and warnings reported by a run are shown through the same overlay system, in their own layer. They are drawn with the familiar wave underline, a severity badge in the gutter and a hover bubble, merged with your annotations: a line with a manual marker and an error shows one bubble listing both (errors first). When the diagnostics change, only the error layer is replaced; your overlay stays as it is, and vice versa.

## Troubleshooting

- **Nothing shows up**: `setOverlay` returns `false` and logs a warning when the target is not found (e.g. called before mounting). Check the console for `[codeblocks overlay]` messages; invalid entries are reported and skipped.
- **The annotation is on the wrong line**: positions are block-local (line 1 is the first line of that block), not the line numbers shown in the editor gutter.
- **A block key does not match**: names are matched first, then the index among all blocks of the app.
- **Element overlays disappear after a run**: the script rendered after `update()` returned; call `refreshOverlay`.

## Markup

Comments and score texts may contain simple formatting markup (`<b>`, `<i>`, `<code>`, lists, …). It is sanitized with the strict rules of the library: scripts, event handlers, form controls, styles and ids are removed. Compiler messages are always rendered as plain text, since they quote student code.
