# Object Manager (`objectManager`)

A built-in [library](Libraries#built-in-libraries) that keeps track of the objects the worker code creates remotely in the DOM. For example, when Java code runs `new Image("...")` or `new Layer(...)`, the Object Manager creates the DOM-side counterpart, reports to the worker when it is ready, and routes all later messages for that object to it.

The Object Manager does not know any object types itself. Other libraries register types with it: [canvasManager](Library-canvasManager) registers `IMAGE` and [domManager](Library-domManager) registers `LAYER`. You can register your own types from a custom library.

- **Id / name:** `objectManager`
- **Depends on:** –
- **Requires:** `data-message-passing` enabled. Place it above every library that uses it.

## Public interface

```javascript
objectManager.registerType(type, factory)
objectManager.get(refOrId, expectedType?)    // → instance | null
objectManager.has(refOrId, expectedType?)    // → boolean
objectManager.delete(refOrId, expectedType?) // → boolean
objectManager.getAll()                       // → instance[]
```

| Method                                   | Description                                                                                                                          |
| ---------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| `registerType(type, factory)`            | Registers a factory for the type name `type` (e.g. `'IMAGE'`). A second registration for the same type replaces the first. See [Factories](#factories). |
| `get(refOrId, expectedType)`             | Returns the DOM-side instance of an object, or `null` if it does not exist or has a different type.                                  |
| `has(refOrId, expectedType)`             | `true` if the object exists (and matches the type).                                                                                  |
| `delete(refOrId, expectedType)`          | Forgets the object. Returns `true` if something was removed. This does not remove any DOM nodes the instance created.               |
| `getAll()`                               | All known instances, in creation order.                                                                                              |

`refOrId` is either the numeric object id or an object reference `{ id, type }`, the way the worker sends it (e.g. the `image` field in a `setBackgroundImage` message). If the reference has a `type`, it must match the stored type. `expectedType` adds another type check.

All registered objects are cleared in `beforeStart()`, so each run starts empty. Registered types are kept until the next reinit.

## Factories

A factory creates the DOM-side instance of a new remote object:

```javascript
factory(attrs, ready, error) // → instance
```

- `attrs`: the attributes the worker sent when creating the object, plus `id` and `type`.
- `ready(payload?)`: call this once the object can be used, synchronously or later (e.g. after an image has loaded). `payload` is sent to the worker with the `ready` reply. Messages that arrive before `ready()` is called are queued and delivered afterwards.
- `error(payload?)`: call this if the object cannot be created. The worker receives a `load-error` reply and the object is removed.

The returned instance can implement:

- `onMessage(cmd, data)`: receives messages sent to this object. `data` is the parsed JSON payload.
- `onQuery(cmd, data, reply)`: receives queries, i.e. messages that expect an answer. Call `reply(payload)` to answer.

Any other properties of the instance are free to use. Other libraries read them through `get()`. For example, a `LAYER` instance exposes its DOM `node` and an `IMAGE` exposes its `src`.

If no factory is registered for a type, the Object Manager stores the plain attributes as the instance and reports the object as ready right away.

## Examples

### Registering a custom type

A custom library below `objectManager` that adds a `PROGRESS` object: a progress bar the worker can create and update.

```javascript
export default {
    create(context) {
        const objectManager = context['objectManager']
        if (!objectManager) {
            console.error('progress requires objectManager above it in the block list.')
            return null
        }

        objectManager.registerType('PROGRESS', (attrs, ready, error) => {
            const bar = $('<progress max="100" value="0"></progress>')
            this.libraryElement.append(bar)
            ready()
            return {
                bar,
                onMessage: (cmd, data) => {
                    if (cmd === 'set') bar.val(data.value)
                },
                onQuery: (cmd, data, reply) => {
                    if (cmd === 'get') reply({ value: Number(bar.val()) })
                },
            }
        })

        return {}
    },
    reset() {
        this.libraryElement.empty()
    },
}
```

### Inspecting objects from the playground

```javascript
export default {
    whenFinished() {
        const layers = objectManager.getAll().filter((o) => o.node)
        console.log(`The program created ${layers.length} layers`)
    },
    update(txt, json) {},
}
```

## Message protocol

The Object Manager handles two worker messages in `onMessage`. You only need this if you write the worker side of a new object type. The Java runtime implements it for its built-in classes.

| Direction       | `cmd` | Fields                                              | Meaning                                                                          |
| --------------- | ----- | --------------------------------------------------- | -------------------------------------------------------------------------------- |
| worker → DOM    | `n`   | `objid`, `type`, `queryId`, `json` (attributes)      | Create object `objid`. If `json` contains `type`, that value wins.                |
| worker → DOM    | `o`   | `objid`, `type`, `cmd`, `json`, `queryId?`           | Message `cmd` for object `objid`. With a `queryId`, it goes to `onQuery`, otherwise to `onMessage`. |
| DOM → worker    | `o`   | `objid`, `type`, `cmd`, `queryId`, `json`            | Reply. `cmd` is `ready` or `load-error` for creation, or the query command for query replies. |

Messages for unknown objects or with a mismatching `type` are logged and dropped.
