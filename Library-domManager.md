# DOM Manager (`domManager`)

A built-in [library](Libraries#built-in-libraries) that lets the worker code create and style HTML elements (*layers*) on top of the playground. Java code uses it through the `Layer` class, e.g. for panels, labels, HUDs or text boxes that are easier to build as HTML than to draw on a canvas.

- **Id / name:** `domManager`
- **Depends on:** [objectManager](Library-objectManager). It must be placed above `domManager`, otherwise `create` logs an error and returns `null`.
- **Requires:** `data-message-passing`.

## Public interface

```javascript
domManager // → {}
```

The DOM Manager has **no public methods**. The block only has to be present: in `create` it registers the `LAYER` object type with the [objectManager](Library-objectManager), and from then on the worker controls everything. From the DOM side, you can reach the layers through the objectManager (see the [example](#accessing-layers-from-the-playground)).

## Behaviour

- **Container:** the first layer creates an overlay `div` that covers the playground's `canvasElement` (`position: absolute`, `overflow: hidden`, `pointer-events: none`). If `canvasElement` is `position: static`, it is switched to `relative`. After a run (`afterStop`), the overlay and all layers are removed.
- **Layers:** each `LAYER` is an absolutely positioned `div`. It is placed in the overlay or, if a parent layer is given, inside that parent. Positions are relative to the parent.
- **Instance:** the objectManager instance of a layer is `{ node, onMessage }`. `node` is the JQuery element.
- **Safe by default:**
    - Text is always set as text, never as HTML.
    - Markdown is rendered by a small built-in renderer that only supports headings (`#`–`######`), `-`/`*`/`+` and `1.` lists, paragraphs, `**bold**`, `*italic*` and `` `code` ``.
    - Class names are filtered to plain identifiers.
    - Background images must come from an `IMAGE` object with a relative or same-origin URL.

### Creation attributes

| Attribute                   | Description                                                            |
| --------------------------- | ---------------------------------------------------------------------- |
| `text`                      | Initial text.                                                          |
| `className`                 | Space-separated CSS classes. Use them to style layers from your own CSS. |
| `parent` / `parentId`       | Parent layer (`{ id, type: 'LAYER' }` or its id). An unknown parent results in a `load-error`. |

### Layer commands

| `cmd`                  | `data`                                                                                           |
| ---------------------- | ------------------------------------------------------------------------------------------------ |
| `setPosition`          | `{ x, y }` or `{ position: { x, y } }` in px                                                     |
| `setSize`              | `{ x, y }` or `{ size: { x, y } }` in px                                                         |
| `setVisible`           | `{ visible }`                                                                                    |
| `setOpacity`           | `{ opacity }` (0–1)                                                                              |
| `setBackgroundColor`   | `{ color }`                                                                                      |
| `setBackgroundImage`   | `{ image: { id } }`, an `IMAGE` object (drawn with `cover`)                                      |
| `setBorderWidth`, `setBorderColor`, `setBorderType` | `{ borderWidth }`, `{ borderColor }`, `{ borderType }` (`none`, `solid`, `dotted`, `dashed`, `double`) |
| `setRoundness`         | `{ roundness }`, the border radius in px                                                         |
| `setShadow`            | `{ offsetX, offsetY, blurRadius, spreadRadius, color }`                                          |
| `setZIndex`            | `{ zIndex }`                                                                                     |
| `setPadding`           | `{ top, right, bottom, left }`                                                                   |
| `setText`, `setMarkdown` | `{ text }`, `{ markdown }`                                                                     |
| `setTextColor`         | `{ color }`                                                                                      |
| `setTextAlign`         | `{ align }`: `LEFT`, `CENTER`, `RIGHT`, `JUSTIFY`                                                |
| `setTextVerticalAlign` | `{ align }`: `TOP`, `MIDDLE`, `BOTTOM`                                                           |
| `setTextShadow`        | `{ offsetX, offsetY, blurRadius, color }`                                                        |
| `setFontSize`          | `{ size }` in px (1–500)                                                                         |
| `setFontFamily`        | `{ family }`: `SANS_SERIF`, `SERIF`, `MONOSPACE`, `ARIAL`, `GEORGIA`, `TIMES_NEW_ROMAN`, `COURIER_NEW`, `VERDANA`, `TREBUCHET_MS`, `IMPACT`, `ROBOTO`, `GEIST`, `HELVETICA` |
| `setFontWeight`        | `{ weight }`: `THIN`, `LIGHT`, `NORMAL`, `MEDIUM`, `BOLD`, `EXTRA_BOLD`                          |

A color is `[r, g, b, a?]`, `{ r, g, b, a? }` (0–255, alpha 0–1), `{ h, s, l, a? }` or `{ h, s, v, a? }` (hue in degrees, the rest 0–1). Invalid values fall back to opaque black.

## Examples

### Worker side (Java)

```java
import de.fau.tf.lgdv.graphics.*;
import de.fau.tf.lgdv.math.Vec2D;

public class DemoApp {
    public static void main(String[] args) {
        Layer panel = new Layer("Hello Layer", "demo-panel");
        panel.setPosition(new Vec2D(16, 16));
        panel.setSize(new Vec2D(300, 140));
        panel.setBackground(new Color(0.11, 0.16, 0.28, 0.88));
        panel.setRoundness(12);
        panel.setPadding(8);
        panel.setTextColor(Color.White);
        panel.setMarkdown("## Layer Example\n- Typed styling\n- Strict markdown");

        Layer badge = new Layer("CHILD", panel); // child layer, positioned inside panel
        badge.setPosition(new Vec2D(190, 96));
        badge.setSize(new Vec2D(90, 28));
        badge.setBackground(new Color(1.0, 0.73, 0.2, 1.0));
        badge.setTextAlign(Layer.TextAlign.CENTER);
        badge.setText("child div");
    }
}
```

### Styling layers with CSS

Layers created with a class name can be styled from the playground:

```javascript
export default {
    setupDOM() {
        this.canvasElement.append(`<style>
            .demo-panel { font-family: Roboto, sans-serif; transition: opacity 0.3s; }
        </style>`)
    },
    update(txt, json) {},
}
```

### Accessing layers from the playground

```javascript
export default {
    whenFinished() {
        objectManager
            .getAll()
            .filter((o) => o.node)
            .forEach((layer) => layer.node.css('outline', '1px dashed red'))
    },
    update(txt, json) {},
}
```

Layers are removed in `afterStop`. Changes like this are only visible while the program is still running (e.g. with `data-keep-alive`).
