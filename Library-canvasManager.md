# Canvas Manager (`canvasManager`)

A built-in [library](Libraries#built-in-libraries) that gives the worker code a 2D drawing surface inside the playground. It handles:

- a `<canvas>` that fills the playground's `canvasElement` and is sized for the device pixel ratio,
- drawing commands sent by the worker (Java `Canvas.fillRect(...)`, `Canvas.drawImage(...)`, …),
- remote `IMAGE` objects (Java `Image`), registered with the [objectManager](Library-objectManager),
- remote `SPRITE` objects (Java `Sprite`): animated frames from a sprite sheet on a sprite layer above the canvas,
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
- **Bundled assets:** a source starting with `@assets/` is resolved against the asset folder shipped with CodeBlocks (`<codeblocks-baseurl>assets/`), so `new Image("@assets/floatingworld/Player1.png")` works no matter where CodeBlocks is installed (`/assets/` in the demo, `.../assCodeQuestion/codeblocks/<version>/assets/` in ILIAS). Use it for all bundled images instead of hard-coding the folder; see [Base URL and Bundled Assets](Mounting#base-url-and-bundled-assets).
- **Tick mode:** if the worker enables tick mode (`setTickMode(true)`), drawing commands are buffered and applied at the start of the next animation frame. Each frame is then drawn in one go, without flicker. Java's `Canvas` sends `frameDone` after the tick listeners ran; only commands up to the last `frameDone` are applied, so a frame whose messages arrive over two animation frames is never shown half drawn. Turning tick mode off (or stopping the program) flushes the buffer immediately.
- **Sprite layer:** a second canvas (`canvas.canvasManager-sprites`) lies on top of the drawing canvas and lets input events pass through. Visible sprites are redrawn on it in every animation frame (sorted by depth) while one of them is animating, independently of the worker's ticks. Everything drawn with `Canvas` stays below the sprites.
- **Payloads:** static `@JSCommand` messages carry their parameters as JSON in `value`. The library parses it and unwraps commands with a single parameter named `value` or `enabled` (e.g. `setFillStyle`, `setTickMode`), so `executeCommand` receives a string/boolean or an object like `{ x, y, w, h }`.
- **After a run** (`afterStop`): ticks and event forwarding stop, the resize observer is removed, and the modifier/button state is cleared. Buffered commands are applied, and sprites stop at their current frame. The canvas content stays visible.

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
        img = new Image("@assets/floatingworld/Player1.png", i -> {}, (i, msg) -> System.err.println(msg));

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

## Sprites

A `Sprite` cuts its frames from a sprite sheet (an `Image`). Frames are numbered row by row across the whole sheet; a sprite uses `frameCount` frames starting at `firstFrame`, so several sprites can share one sheet (e.g. one animation per row). The animation runs in the browser: after `play()` no further messages are needed.

```java
Image sheet = new Image("@assets/snowman/snowman.webp");
// 90 x 53 px per frame, 61 frames per variant: frames 61..121 are the second variant, 43 fps, no loop
Sprite snowman = new Sprite(sheet, 90, 53, 61, 61, 43, false);
snowman.show(new Vec2D(200, 120), 1.0, new Vec2D(0.5, 0.6)); // put it on the sprite layer
snowman.setDepth(3);                                           // larger depth = in front
snowman.setOnEnded(s -> System.out.println("melted"));
snowman.play();
```

| Java                                        | Description |
| ------------------------------------------- | ----------- |
| `new Sprite(image, fw, fh)`                 | All frames of the sheet, 12 fps, looping. |
| `new Sprite(image, fw, fh, first, count, fps[, loop])` | `count = -1`: all frames from `first` on. |
| `play()`, `play(reverse)`, `play(fps, reverse)`, `play(fps, fromFrame, reverse)` | Starts the animation, from the current frame or from `fromFrame` (relative to `firstFrame`, `Sprite.CURRENT_FRAME` = current). |
| `pause()` / `stop()`                        | Stops at the current frame / stops and goes back to frame 0. |
| `setFrame(frame)`, `setLoop(loop)`          | Shows a frame / changes looping. |
| `show(position[, scale, anchor])`, `hide()` | Adds the sprite to / removes it from the sprite layer (retained drawing). |
| `setPosition`, `setScale`, `setAnchor`, `setDepth` | Changes the placement on the sprite layer. |
| `draw(position[, scale, anchor])`           | Draws the current frame once onto the canvas (immediate drawing, buffered in tick mode). |
| `setOnEnded(callback)`                      | Called when a non-looping animation reached its last (in reverse: first) frame. |

`Canvas.getSize()` returns the canvas size in CSS pixels (the coordinates all drawing commands use), `Canvas.getPixelRatio()` the device pixel ratio. `Canvas.getScreenDimensions()` still returns device pixels.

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

`SPRITE` objects are created with `{ image, frameWidth, frameHeight, firstFrame, frameCount, fps, loop }` (`image` is the id of a ready `IMAGE`) and reply `ready` with `{ frameCount, columns, rows }`. They accept `play { fps, fromFrame, reverse }`, `pause`, `stop`, `setFrame { frame }`, `setLoop { loop }`, `show { position, scale, anchor }`, `hide`, `setPosition { position }`, `setScale { scale }`, `setAnchor { anchor }`, `setDepth { depth }` and `draw { position, scale, anchor }`, and send the object event `ended` with `{ frame }`.

`frameDone` (no data) closes the commands of one frame in tick mode. The reply to `getScreenSize` also contains `cssWidth`, `cssHeight` and `pixelRatio`.

The library sends these messages to the worker:

- `input`: `json` is `{ t: type, m: { p: { x, y }, b: buttons }, d: { ctrl, alt, shift, meta }, k: { key, code, keyCode } }`
- `tick`: `{ time, delta }` in seconds, also as `json`
