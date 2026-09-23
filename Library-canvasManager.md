# Canvas Manager (`canvasManager`)

A built-in [library](Libraries#built-in-libraries) that gives the worker code a 2D drawing surface inside the playground. It handles:

- a `<canvas>` that fills the playground's `canvasElement` and is sized for the device pixel ratio,
- drawing commands sent by the worker (Java `Canvas.fillRect(...)`, `Canvas.drawImage(...)`, …),
- remote `IMAGE` objects (Java `Image`), registered with the [objectManager](Library-objectManager),
- mouse and keyboard events that are forwarded to the worker,
- an animation tick (`requestAnimationFrame`) that is forwarded to the worker, with optional frame buffering.

- **Id / name:** `canvasManager`
- **Depends on:** [objectManager](Library-objectManager). It must be placed above `canvasManager`, otherwise `create` logs an error and returns `null`.
- **Requires:** `data-message-passing`, and usually `data-keep-alive` so the program keeps receiving events after `main` has returned.

## Public interface

```javascript
canvasManager.getContext()               // → CanvasRenderingContext2D | null
canvasManager.allowMouseClickEvents()    // mousedown, mouseup, click
canvasManager.allowMouseMoveEvents()     // mousemove, mouseenter, mouseleave
canvasManager.allowAllMouseEvents()      // all of the above
canvasManager.allowAllKeyboardEvents()   // keydown, keyup
canvasManager.allowAllInputEvents()      // all mouse and keyboard events
canvasManager.forbidAllInputEvents()     // no events at all
canvasManager.enableTicks()
canvasManager.disableTicks()
```

| Method                   | Description                                                                                                                                  |
| ------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------- |
| `getContext()`           | The 2D context of the canvas. The context is recreated whenever the canvas is resized, so call `getContext()` every time instead of storing the result. `null` before `setupDOM`. |
| `allow…Events()`         | Adds events to the set that is forwarded to the worker. These calls add to the set and never remove anything. By default, only `click` and `keyup` are forwarded. |
| `forbidAllInputEvents()` | Stops forwarding all input events. Use it before the `allow…` calls to replace the default set.                                            |
| `enableTicks()`          | Starts sending a `tick` to the worker on every animation frame (while a program runs).                                                       |
| `disableTicks()`         | Stops the ticks.                                                                                                                             |

The worker can also change the tick and event settings itself (see [Worker messages](#worker-messages)).

## Behaviour

- **Canvas:** in `setupDOM` the library reuses the first `<canvas>` inside `canvasElement`, or appends one (`width/height: 100%`). The canvas gets `tabindex="0"` so it can receive keyboard focus. Key events only arrive while the canvas has focus (click it first).
- **Resize:** while a program runs, a `ResizeObserver` keeps the canvas resolution in sync with its size. Coordinates are CSS pixels, and the device pixel ratio is applied automatically.
- **Images:** `IMAGE` objects may only load relative URLs or HTTP(S) URLs of the same origin. Other sources (data URLs, other domains, `//host/...`) are rejected with a `load-error`.
- **Tick mode:** if the worker enables tick mode (`setTickMode(true)`), drawing commands are buffered and applied at the start of the next animation frame. Each frame is then drawn in one go, without flicker. Turning tick mode off flushes the buffer immediately.
- **After a run** (`afterStop`): ticks and event forwarding stop, the resize observer is removed, and the modifier/button state and command buffer are cleared. The canvas content stays visible.

## Examples

### Choosing input events in the playground

```javascript
export default {
    init() {
        canvasManager.forbidAllInputEvents()
        canvasManager.allowMouseClickEvents()
        canvasManager.allowAllKeyboardEvents()
    },
    update(txt, json) {},
}
```

### Drawing from the DOM side

The context is a normal `CanvasRenderingContext2D`, so the playground can draw on the same canvas, e.g. an overlay after the program finished:

```javascript
export default {
    whenFinished() {
        const ctx = canvasManager.getContext()
        if (!ctx) return
        ctx.fillStyle = 'rgba(0, 0, 0, 0.5)'
        ctx.fillRect(0, 0, 120, 24)
        ctx.fillStyle = 'white'
        ctx.fillText('Finished', 8, 16)
    },
    update(txt, json) {},
}
```

### Worker side (Java)

```java
import de.fau.tf.lgdv.graphics.*;
import de.fau.tf.lgdv.math.Vec2D;
import de.fau.tf.lgdv.math.Int2D;

public class DemoApp {
    static Image img;

    static void onMouseEvent(MouseEventType type, MouseInfo mouse, ModifiersInfo modifiers) {
        if (img != null && type == MouseEventType.MOUSE_DOWN) {
            Canvas.drawImage(img, mouse.position, 0.5, new Vec2D(0.5, 1));
        }
    }

    static void onTick(double time, double delta) {
        Canvas.clear();
        Canvas.circle(160 + 100 * Math.cos(time), 120, 10, true);
    }

    public static void main(String[] args) {
        img = new Image("/path/to/sprite.png", i -> {}, (i, msg) -> System.err.println(msg));

        Canvas.addMouseEventListener(DemoApp::onMouseEvent);
        Canvas.addTickEventListener(DemoApp::onTick);
        Canvas.setTickMode(true);
        Canvas.enableTicks();

        Int2D size = Canvas.getScreenDimensions();
        System.out.println("Canvas size: " + size.x + "x" + size.y);
    }
}
```

Mouse-down events are only forwarded if the playground allowed them (e.g. `canvasManager.allowMouseClickEvents()`). See `public/examples/canvas` for a complete configuration.

## Worker messages

These are the messages the library understands (via `onMessage`), for reference when you implement a worker-side API:

| `cmd`                                                                                          | `data`                                             |
| ---------------------------------------------------------------------------------------------- | -------------------------------------------------- |
| `enableTicks`, `disableTicks`                                                                  | –                                                  |
| `setTickMode`                                                                                  | boolean                                            |
| `getScreenSize`                                                                                | `{ queryId }`. The reply is `getScreenSizeReply` with `{ width, height }` in device pixels. |
| `enableInputEvent`, `disableInputEvent`                                                        | event name, e.g. `'mousemove'`                     |
| `setStrokeStyle`, `setFillStyle`, `setFont`, `setTextAlign`                                     | string                                             |
| `setLineWidth`                                                                                 | number                                             |
| `beginPath`, `closePath`, `stroke`, `fill`, `save`, `restore`                                   | –                                                  |
| `moveTo`, `lineTo`, `translate`, `scale`                                                        | `{ x, y }`                                         |
| `fillRect`, `strokeRect`, `clearRect`                                                           | `{ x, y, w, h }`                                   |
| `arc`                                                                                          | `{ x, y, radius, startAngle, endAngle, anticlockwise }` |
| `fillText`, `strokeText`                                                                        | `{ text, x, y }`                                   |
| `rotate`                                                                                       | `{ angle }`                                        |
| `clear`                                                                                        | optional fill color (string). Also resets the transform. |

`IMAGE` objects accept the object message `draw` with `{ position | x,y, size | width,height, scale, anchor }`.

The library sends these messages to the worker:

- `input`: `json` is `{ t: type, m: { p: { x, y }, b: buttons }, d: { ctrl, alt, shift, meta }, k: { key, code, keyCode } }`
- `tick`: `{ time, delta }` in seconds, also as `json`
