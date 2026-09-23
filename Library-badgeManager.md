# Badge Manager (`badgeManager`)

A built-in [library](Libraries#built-in-libraries). The Badge Manager shows a row of badges (small achievements with an image, title and description) below its library block. Badges start hidden and are revealed once the tests linked to them pass. It is designed to work with the [testManager](Library-testManager), but it can also be controlled directly.

- **Id / name:** `badgeManager`
- **Depends on:** a `DATA` block named `badges` (see below)
- **Used by:** [testManager](Library-testManager) (optional). Place `badgeManager` above it.

## Badge data

The badges are defined in a `DATA` block named **`badges`**:

```json
{
    "url": "https://example.com/badges",
    "ex": "A01",
    "items": [
        { "id": "app", "file": "badge_app.jpg", "title": "Real <b>Class</b>", "desc": "Create the correct class." },
        { "id": "out", "file": "badge_out.jpg", "title": "With <b>Text</b>", "desc": "Print any text." },
        { "id": "all", "file": "badge_all.jpg", "title": "<b>Master</b>ful!", "desc": "Write a complete solution.", "surprise": true }
    ]
}
```

| Field               | Description                                                                                  |
| ------------------- | -------------------------------------------------------------------------------------------- |
| `url`, `ex`         | Base URL and exercise id. Images are loaded from `url/ex/file`. Both are also used as keys for the stored badge state. |
| `items[].id`        | Badge id. Tests refer to a badge by this id.                                                 |
| `items[].file`      | Image file name.                                                                             |
| `items[].title`, `items[].desc` | Title and description. May contain HTML.                                         |
| `items[].surprise`  | If `true`, the title and description are hidden (`???`) until the badge is earned.          |
| `items[].combine`   | `"\|"` reveals the badge if **any** linked test passes. By default, **all** linked tests must pass. |

If the data is missing or invalid, the library shows a hint with an example instead of the badges.

## Public interface

```javascript
badgeManager.checkBadges(tests)
badgeManager.setBadge(id, state, store?)
badgeManager.hasValidBadgeData()          // → boolean
badgeManager.setStorageHandlers(getter, setter)
```

| Method                            | Description                                                                                                         |
| --------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| `checkBadges(tests)`              | Takes a flat list of test results `{ ok, badge }` (`badge` is an id or an array of ids) and reveals or hides every badge accordingly. The [testManager](Library-testManager) calls this after each run. |
| `setBadge(id, state, store)`      | Reveals (`state = true`) or hides a single badge. With `store = true`, the new state is persisted: showing awards the badge, hiding revokes it. By default, `store` is `true` when showing and `false` when hiding. So a failed test hides a badge for this run, but the badge stays awarded. |
| `hasValidBadgeData()`             | `true` if a valid `badges` DATA block exists.                                                                       |
| `setStorageHandlers(getter, setter)` | Replaces how earned badges are persisted, then shows the badges the new handlers already store. See [Storage](#storage). |

## Storage

By default, earned badges are stored in the browser's `localStorage` under the key `cb-badges`, in the form `{ [url]: { [ex]: { [badgeId]: true } } }`. A revoked badge is removed from this object. For backwards compatibility, the old key `gdi-badges` is read if `cb-badges` does not exist.

When the page loads (`setupDOM`), every stored badge is shown right away, without waiting for a run.

To store badges somewhere else (e.g. on a server), install your own handlers:

```javascript
badgeManager.setStorageHandlers(
    (id, badges) => myStore.load() ?? {},           // returns the whole stored object
    (id, badges, stored) => myStore.save(stored)     // persists the whole stored object
)
```

`badges` is the content of the `badges` DATA block. `id` is the badge that is being stored.

## Example

Revealing badges from the playground without the testManager:

```javascript
export default {
    update(txt, json) {
        badgeManager.checkBadges([
            { ok: txt.trim() !== '', badge: 'out' },
            { ok: txt.includes('Hello World'), badge: ['out', 'all'] },
        ])
    },
}
```
