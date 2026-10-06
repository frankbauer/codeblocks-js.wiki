# Tile Map (`tileMap`)

A built-in [library](Libraries#built-in-libraries) that draws 2D pixel art maps made of 16 x 16 px tiles: terrain (land, water with automatic coasts), decorations (trees, houses, paths, routes), fog, static and animated sprites (castle, volcano, flashing level points, a book that opens, ...) and characters that walk from cell to cell. Java programs build and control the map with the classes in `de.fau.tf.lgdv.tilemap`.

- **Id / name:** `tileMap`
- **Depends on:** [objectManager](Library-objectManager) for the RPC mode (optional for the command queue mode). Place it above `tileMap`.
- **Input:** clicks on the map are reported by `tileMap` itself. For keyboard input add [canvasManager](Library-canvasManager) above `tileMap` and allow the key events (`canvasManager.allowAllKeyboardEvents()`). The tile map canvas lies on top of the canvasManager canvases and lets input events pass through.
- **Examples:** `public/examples/tilemap` (command queue) and `public/examples/tilemap-interactive` (RPC, W A S D keys). `index-tilemap.html` shows both in the dev server.

## Two ways to talk to the map

| Mode              | Settings                                   | How it works                                                                                                         |
| ----------------- | ------------------------------------------ | -------------------------------------------------------------------------------------------------------------------- |
| **RPC**           | `data-message-passing` (+ `data-keep-alive` for events after `main`) | Every method call is sent to the playground right away. Events (clicks, finished steps, finished animations) call the Java callbacks. |
| **Command queue** | none                                       | While a `CommandBuffer` is active, all calls are recorded. `sendCommands()` hands them to the playground, which replays them after `main` finished. No events. |

The mode is chosen per object when it is created. Neither mode waits for the playground: everything the Java methods return (positions, terrain, ...) is kept on the Java side, so both modes behave the same.

```java
import de.fau.tf.lgdv.runtime.CommandBuffer;
import de.fau.tf.lgdv.tilemap.*;

CommandBuffer commands = new CommandBuffer();
commands.activate();                       // omit these lines for the RPC mode

int W = Terrain.WATER, L = Terrain.LAND;
TileMap map = new TileMap(Theme.VALLEY, new int[][] {
    {W, W, W, W, W, W},
    {W, L, L, L, L, W},
    {W, L, L, L, L, W},
    {W, W, W, W, W, W},
});
new MapSprite(map, SpriteType.CASTLE, 2, 1);
MapCharacter hero = new MapCharacter(map, CharacterType.HERO, 1, 2);
hero.moveRight();
hero.moveNE();
hero.goTo(4, 1);

commands.sendCommands();
```

## Java API (`de.fau.tf.lgdv.tilemap`)

All 2D arrays are indexed `[row][column]`, so they look like the map in the source code. Coordinates are `(column, row)`; north is up (`row - 1`).

### Constants

| Class           | Kind        | Content |
| --------------- | ----------- | ------- |
| `Theme`         | enum        | `VALLEY`, `BEACH`, `DESERT`, `SNOW`. All themes use the same tile layout. |
| `Terrain`       | `int`       | Terrain tiles: `LAND`, `WATER`, water variants (`WATER_WAVES`, `WATER_ISLETS`, ...) and all coast tiles (`COAST_N`, `COAST_E_S`, `COAST_N_SE`, ...). `isWater(tile)`, `isLand(tile)`. |
| `Decoration`    | `int`       | `NONE`, trees, flowers, houses, `PATH` and its pieces, `ROUTE_*` (dotted routes), `ROCKS_*`, `CLOUD_*`, ... |
| `SpriteType`    | enum        | Everything a `MapSprite` can show: all single decorations, the multi-tile `VILLAGE` (2 x 2) and `CASTLE` (3 x 2) and the animated sprites `VOLCANO`, `ARROW`, `LEVEL_POINT_RED/YELLOW`, `BOOK`, `DUCK_*`, `SHARK`, `SHARK_SWIMMING`, `SHIPWRECK`, `GRASS_WIND*`, `WATER_RIPPLES*`. `columns`, `rows`, `animated`. |
| `CharacterType` | enum        | `HERO` (walks on land) and `SHIP` (sails on water). `onWater`, `speed`, `canEnter(terrain)`. |
| `Direction`     | enum        | `N`, `NE`, `E`, `SE`, `S`, `SW`, `W`, `NW` (and `UP`, `DOWN`, `LEFT`, `RIGHT`), with `dx`, `dy`. `Direction.of(dx, dy)`. |

The values of `Terrain` and `Decoration` are the tile indices in the theme sheets (20 tiles per row), so a map keeps its meaning in every theme. These classes are generated from `tilemap.json` (see [Assets](#assets)).

### `TileMap`

| Method | Description |
| ------ | ----------- |
| `new TileMap(theme, int[][] terrain)`, `new TileMap(theme, columns, rows)` | Creates the map (the second one filled with water). The last created map is shown. |
| `setTerrain(c, r, tile)`, `setTerrain(int[][])`, `fillTerrain(c1, r1, c2, r2, tile)`, `getTerrain(c, r)` | Terrain layer. |
| `setDecoration(c, r, tile)`, `setDecorations(int[][])`, `getDecoration(c, r)` | Decoration layer on top of the terrain. |
| `setFog(c, r, level)`, `setFog(int[][])`, `fillFog(level)`, `reveal(c, r, radius)`, `getFog(c, r)` | Clouds above everything: `FOG_NONE`, `FOG_LIGHT`, `FOG_MEDIUM`, `FOG_DENSE`. |
| `setAutoTiling(enabled)` | Automatic coasts for `Terrain.WATER` and connected `Decoration.PATH` tiles (default on). Other tiles are always drawn as they are. |
| `setTheme(theme)` | Switches the look. |
| `setZoom(zoom)`, `follow(character)` | Screen pixels per tile pixel (`ZOOM_FIT` = fit the whole map, default), and a character the view follows. |
| `showGrid(visible)` | Grid with cell coordinates. |
| `setBlocked(c, r, blocked)`, `isBlocked`, `isInside`, `canEnter(type, c, r)` | Walkability (Java side only). |
| `setOnTileClicked((map, c, r) -> ...)` | Click on a cell (RPC mode). |

### `MapSprite`

`new MapSprite(map, SpriteType, column, row)` places a sprite; (column, row) is its top left cell. Sprites taller or wider than their cells are drawn bottom-centered on them. Animated sprites start their default animation.

| Method | Description |
| ------ | ----------- |
| `play()`, `play(animation)`, `play(animation, loop)` | Plays the default or a named animation (see the `SpriteType` docs, e.g. `"open"`/`"close"` of `BOOK`, `"smoke"`/`"sparks"`/`"lava"` of `VOLCANO`). |
| `stop()`, `setFrame(frame)` | Stops at the current / a given frame. |
| `setPosition(c, r)`, `moveTo(c, r, seconds)` | Moves immediately / glides. |
| `show()`, `hide()`, `setDepth(depth)`, `remove()` | Visibility, drawing order within a row, removal. |
| `setOnAnimationEnded((sprite, animation) -> ...)` | A non-looping animation finished (RPC mode). |

### `MapCharacter`

`new MapCharacter(map, CharacterType, column, row)`. Moves are queued and animated one after the other; the methods return immediately. A step the character cannot make (wrong terrain, blocked, outside, or a diagonal step across a corner) is not queued, the character only turns.

| Method | Description |
| ------ | ----------- |
| `moveUp()`, `moveDown()`, `moveLeft()`, `moveRight()`, `moveNE()`, `moveSE()`, `moveSW()`, `moveNW()` | One step, `false` if not possible. |
| `move(direction)`, `move(direction, steps)` | One / several steps (stops at an obstacle, returns the number of steps). |
| `goTo(c, r)` | Shortest path around obstacles (8 directions), `false` if unreachable. |
| `canMove(direction)`, `getColumn()`, `getRow()`, `getDirection()` | State after all queued moves. |
| `face(direction)`, `pause(seconds)`, `teleport(c, r)`, `setSpeed(tilesPerSecond)` | Queued like the moves. |
| `stopMoving()`, `show()`, `hide()`, `remove()` | |
| `isMoving()`, `waitUntilIdle()` | Steps still running / blocks until they are done (RPC mode). |
| `setOnStep((ch, c, r) -> ...)`, `setOnIdle(ch -> ...)` | After every step / when the queue ran empty (RPC mode). |

Each character has an animation per direction (the `HERO` uses its left/right animation for diagonal steps) and an idle animation.

## Public interface

```javascript
tileMap.ready()                 // → Promise of the parsed tilemap.json
tileMap.getDescription()        // → tilemap.json (after ready)
tileMap.getMap()                // → the map that is shown (internal state, read only)
tileMap.replay(commands)        // replays recorded commands (CommandBuffer format)
tileMap.cellAt(clientX, clientY) // → { col, row } | null
```

## Assets

The art lives in `art/Tiles` (tile sheets and Aseprite files). `art/Tiles/build_tilemap.py` writes

- `public/assets/tilemap/tilemap.json`: the description below,
- `public/assets/tilemap/themes/*.png`: the four tile sheets,
- `public/assets/tilemap/sprites/*.png`: the animated sprites, exported from Aseprite as horizontal strips,
- `public/assets/tilemap/LICENSE`: copy of `art/Tiles/LICENSE`. The art was created by T. Miehm and is licensed under CC BY-NC 4.0; credit "Tile map art by T. Miehm".
- with `--java <teavm-javac>/compiler/src/classlibApi/java`: the generated `Terrain`, `Decoration`, `SpriteType`, `CharacterType` and `Theme` classes.

```
python3 art/Tiles/build_tilemap.py --java ../../teavm/teavm-javac/compiler/src/classlibApi/java
```

### `tilemap.json`

```jsonc
{
  "format": "codeblocks-tilemap", "version": 1,
  "tileSize": 16,
  "sheet": { "columns": 20, "rows": 10 },         // layout shared by all theme sheets
  "themes": { "valley": { "image": "themes/valley.png", "background": "#5f9ff7" }, ... },
  "defaultTheme": "valley",
  "tiles": [                                       // every tile of the sheet layout
    { "id": 0,   "name": "LAND",    "layer": "terrain", "kind": "land",  "group": "land" },
    { "id": 102, "name": "COAST_N", "layer": "terrain", "kind": "water", "group": "coast", "land": ["N"] },
    { "id": 57,  "name": "PATH",    "layer": "decoration", "group": "path", "connects": ["N","E","S","W"] },
    { "id": 142, "name": "CLOUD_DENSE_N", "layer": "decoration", "group": "fog", "fogLevel": 3 },
    ...
  ],
  "autotiles": {
    "coast": { "mode": "blob", "appliesTo": [1], "neighbour": "land",
               "tiles": { "": 1, "N": 102, "E S": 41, "N SE": 122, ... }, "fallback": 26 },
    "path":  { "mode": "cardinal", "appliesTo": [57], "neighbour": "path", "tiles": { "N S": 16, ... } },
    "fog":   { "mode": "frame", "levels": { "3": { "frame": [[141,142,143],[161,162,163],[181,182,183]],
                                                   "single": [140,144,180,184] }, ... } }
  },
  "sprites": {
    "CASTLE":  { "tiles": [[95,96,97],[115,116,117]], "footprint": [3, 2] },   // from the theme sheet
    "VOLCANO": { "image": "sprites/vulcano.png", "frameWidth": 78, "frameHeight": 68, "frames": 33,
                 "durations": [100, ...],                                     // ms per frame
                 "animations": { "smoke": { "from": 1, "to": 7, "loop": true }, ... },
                 "default": "smoke", "footprint": [5, 4],
                 "themes": { "snow": { "image": "sprites/vulcanoWinter2.png", ... } } },
    ...
  },
  "characters": {
    "HERO": { "image": "sprites/char.png", "frameWidth": 16, "frameHeight": 16, "frames": 15,
              "durations": [...], "animations": { "idle": {...}, "walkLeft": {...}, ... },
              "idle": "idle", "walksOn": "land", "speed": 4,
              "directions": { "N": "walkBackward", "NE": "walkRight", ... } },
    ...
  }
}
```

- **Coast keys** list the land neighbours of a water cell: the sides `N E S W`, and the diagonals `NE SE SW NW` whose two adjacent sides are water. The sheets contain 43 of the 47 combinations; the four with three diagonal neighbours use `fallback`.
- **Path keys** list the neighbouring path tiles (`N E S W`).
- **Fog** uses the 3 x 3 frame of its level; a fog cell without a fogged neighbour on two opposite sides uses one of the single clouds.
- **Sprites** either reference tiles of the theme sheet (`tiles`) or a strip image with per-frame durations and named animations. `themes` overrides the entry for a theme.
- **Characters** pick the animation for a movement direction from `directions`. With `"idle": null` the character keeps its last direction animation when it stands still (the ship keeps rocking).

## Message protocol

Object types registered with the objectManager (or replayed from a command buffer):

| Type           | Created with                                                           | Commands                                                                                                                                                       | Events |
| -------------- | ---------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------ |
| `TILEMAP`      | `theme, columns, rows, terrain[], decorations[], fog[], autoTiling, zoom` (flat arrays, row by row) | `setTerrain {col,row,tile}`, `setTerrainAll {tiles}`, `setDecoration`, `setDecorationsAll`, `setFog {col,row,level}`, `setFogAll`, `reveal {col,row,radius}`, `setTheme {theme}`, `setAutoTiling {enabled}`, `setZoom {zoom}`, `follow {character}`, `showGrid {visible}`, `listenClicks {enabled}` | `click {col,row}` |
| `MAPSPRITE`    | `map, sprite, col, row`                                                | `setPosition {col,row}`, `moveTo {col,row,seconds}`, `play {animation?,loop?}`, `stop`, `setFrame {frame}`, `setVisible {visible}`, `setDepth {depth}`, `remove` | `ended {animation}` |
| `MAPCHARACTER` | `map, character, col, row, dir, speed`                                 | `walk {steps:[{col,row,dir}]}`, `face {dir}`, `pause {seconds}`, `teleport {col,row}`, `setSpeed {speed}`, `cancel`, `setVisible {visible}`, `remove`; query `whenIdle` | `step {col,row}`, `idle {col,row}` |

In command queue mode, `CommandBuffer.sendCommands()` posts the commands as result; `tileMap` replays the entries whose `object.type` is one of the types above in `whenFinished(args, resultData)`.

## Behaviour

- One map is shown at a time: the last one created. A new run clears all maps.
- The map keeps animating after the program ended, until the next run starts.
- Every sprite and character gets a random tempo (frame durations +-15%, `TEMPO_JITTER`) and starts its looping animations at a random frame, so many animated tiles do not move in sync. Animations that play once (e.g. the book's `"open"`) always start at their first frame.
- Without a zoom, the map is scaled to fit the playground, in whole multiples from 2x on so the pixel art stays even.
- Out of map cells count as water for the coasts and as unwalkable for characters.
