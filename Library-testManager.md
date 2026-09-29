# Test Manager (`testManager`)

A built-in [library](Libraries#built-in-libraries). The Test Manager renders a test protocol below its library block after each run. The playground supplies the actual test logic as a callback. The Test Manager also has helpers to enable or disable test code in hidden blocks before a run, and to check the structure of Java, JavaScript and Python code (classes, methods, attributes, local variables, control structures), using the compiler's syntax tree or a source parser.

- **Id / name:** `testManager`
- **Depends on:** [badgeManager](Library-badgeManager) (optional). If a badge manager is placed above it, test results are passed on so badges get revealed.

## Public interface

```javascript
testManager.registerCallback(callback)
testManager.enableTestCode(name, code)                 // → string
testManager.disableTestCode(name, code)                // → string
testManager.setTestCodeEnabled(name, enabled, code)    // → string

testManager.getLanguage() / setLanguage(language)
testManager.hasAST()
testManager.enableAST() / disableAST() / isASTEnabled()
testManager.enableSourceParsing() / disableSourceParsing() / isSourceParsingEnabled()

// the same in every set: testManager (the app's language), .java, .javascript, .python
parse(code?)                 // → Structure (at the top level also parse(code?, language?))
parseSourceCode(code?)       // → Structure, queried by this set until the next run (top level: (code?, language?))
getStructure()               // → the Structure this set queries
findClass(…) / findMethod(…) / findConstructor(…) / findAttribute(…)
findFunction(…) / findGlobal(…) / findLocalVariable(…)
findControlStructures(…) / hasControlStructure(…)

testManager.java.hasAST() / getAST() / typeToString(node)
```

### `registerCallback(callback)`

Registers the function that evaluates a run. It is called in the library's `update()` after every run:

```javascript
callback(txt, json, ast) // → TestResult[]
```

- `txt`, `json`: the output of the run, as in [`update(txt, json)`](Sandbox#methods-to-implement).
- `ast`: the syntax tree of the last compilation. This is only defined if `data-emit-ast` is enabled and the compiler produced one.

Each `TestResult` is:

| Field    | Description                                                                                 |
| -------- | ------------------------------------------------------------------------------------------- |
| `ok`     | `true` (passed), `false` (failed) or `undefined` (could not be tested, shown crossed out).  |
| `text`   | Description shown in the protocol. May contain HTML; it is passed through `sanitizeMarkup` (strict: formatting only, no inputs). Wrap student values in `escapeText(...)`. |
| `badge`  | Optional badge id (or array of ids) this test contributes to. See [badgeManager](Library-badgeManager). |
| `sub`    | Optional list of sub-tests (rendered as a nested list).                                     |
| `hidden` | If `true`, the test is not shown in the protocol but still counts for badges.              |

Register the callback once, typically in the playground's `setupDOM()`. The protocol stays hidden until the first result and is hidden again on `reset()`.

### Enabling and disabling test code

Test code sections are marked with comment lines in a (usually hidden) code block:

```java
/* TEST START randomColor */
randomColorTest();
/* TEST END randomColor */
```

`enableTestCode`, `disableTestCode` and `setTestCodeEnabled` toggle **all** sections with that name. A disabled section has every line prefixed with `//~`, so the line count never changes and compiler errors still point to the right line.

`code` is either:

- a string: the altered string is returned, or
- an entry of [`alterCodeBeforeRun(code)`](Sandbox#altering-the-code-before-a-run): the entry is changed via `set()`, so only the upcoming run is affected. The altered string is returned as well.

### Checking the structure of the code

The Test Manager can check what the code declares:
- classes, methods, constructors and attributes,
- module-level functions and variables,
- inside a method: local variables and control structures (`if`, loops, `switch`, `try`).

It works for Java, JavaScript and Python. There is one set of the same functions per language, plus the top level:

| Object                   | Language                                                                                          |
| ------------------------ | ------------------------------------------------------------------------------------------------- |
| `testManager`            | The app's language (`this.LANGUAGE`). `setLanguage()` overrides it. If the language isn't supported, it is detected from the code. `getLanguage()` returns the one in use. |
| `testManager.java`       | Java                                                                                              |
| `testManager.javascript` | JavaScript                                                                                        |
| `testManager.python`     | Python                                                                                            |

A set queries one structure (see below) per run. It is the first one available of:

1. the result of the set's `parseSourceCode()` in this run,
2. for Java only, the compiler's **AST**,
3. the **source parser** run on `this.CODE` (all code blocks joined as for the compiler), parsed on first use.

The **AST** needs the `emitAST` setting (`data-emit-ast`) and a compiler that produces one. Currently that is only **Java v102**. Without an AST, `testManager.java` uses the source parser and logs a warning once per run. For code that compiles, both give the same result.

The **source parsers** read the code directly. They also work on code that doesn't compile and in `alterCodeBeforeRun`, before the AST of the run exists. They are heuristic: they recognize declarations in common formatting, and unusual syntax may be missed. For Java, the AST is the more reliable source.

```javascript
testManager.java.parse(code?)            // parses → Structure, changes nothing
testManager.java.parseSourceCode(code?)  // parses → Structure, testManager.java queries it for the rest of the run
testManager.java.getStructure()          // the Structure testManager.java queries
testManager.parseSourceCode(code?, language?) // like the above, for the given language (default: getLanguage())
```

`code` is a string or a list of code entries (for example the `code` of `alterCodeBeforeRun`). It defaults to `this.CODE`.

**Caching.** Everything is cleared before each compilation, so a run never sees the structures of the run before.
- `parse` and `parseSourceCode` cache their results by language and source text. Calling them again with the same code and language returns the same structure without parsing again. Different code or a different language gives a new structure.
- `parseSourceCode` stores the result for its language only, and the last call per language wins. `testManager.python.parseSourceCode(…)` does not change what `testManager.java` queries. The top-level `parseSourceCode(code, 'java')` is the same as `testManager.java.parseSourceCode(code)`. The top-level find functions only see it if `'java'` is the current language.
- `parse` never changes what is queried. To query a parsed structure without storing it, pass it along: as `scope` of `findClass(es)`, or as the last argument of `findFunction(s)` / `findGlobal(s)`. Classes from it can be passed to `findMethod` and the other class functions directly:

```javascript
const solution = testManager.java.parse(code.filter((c) => c.type === 'solution'))
testManager.java.findClasses('*', undefined, solution)                          // its classes
testManager.java.findFunction('randomColor', ['int[]'], 'int', 'static', solution) // its module-level functions
```

**Switching sources off.** These settings apply to all sets and are kept across runs:
- `disableAST()`: `testManager.java` never uses the AST, and `hasAST()` returns `false`.
- `disableSourceParsing()`: `this.CODE` is never parsed automatically. A set without a `parseSourceCode()` result (and, for Java, without an AST) then queries an empty structure (`source: 'none'`) and logs a warning. Explicit `parse()` and `parseSourceCode()` calls still work.
- `enableAST()` / `enableSourceParsing()` switch them on again. `isASTEnabled()` / `isSourceParsingEnabled()` return the settings.

A structure is a map of the declarations:

```javascript
{
    language: 'java',        // 'java', 'javascript' or 'python'
    source: 'ast',           // 'ast', 'parser' or 'none' (empty, see disableSourceParsing)
    classes: { 'MyApp': Class, 'MyApp.Inner': Class },   // by qualified name, nested classes included
    functions: { area: [Function] },                     // module-level functions, all overloads
    attributes: { MAX: Attribute },                      // module-level variables
}
```

#### Find functions

Every set has these functions. Each `find…` returns the first match or `undefined`. The plural variants (`findClasses`, `findMethods`, …) take the same arguments and return all matches, for example all overloads of a method.

```javascript
findClass(name, modifiers?, scope?)                     // → Class
findMethod(cl, name, params?, returnType?, modifiers?)  // → Method
findConstructor(cl, params?, modifiers?)                // → Method
findAttribute(cl, name, type?, modifiers?)              // → Attribute
findFunction(name, params?, returnType?, modifiers?, structure?)  // → Function (module level)
findGlobal(name, type?, modifiers?, structure?)                   // → Attribute (module-level variable)
findLocalVariable(fn, name, type?, isFinal?)            // → LocalVariable
findControlStructures(fn, kind?)                        // → ControlStructure[]
hasControlStructure(fn, kind)                           // → boolean
```

- **`cl`** is a class returned by `findClass`, or a class name. If the class is missing, nothing matches, so you don't need to check before calling.
- **`findClass`** also finds nested classes. `name` may be the simple name (`'Inner'`) or the qualified name (`'Outer.Inner'`). Pass a class as `scope` to search only the classes nested in it, or a structure to search that structure.
- **`structure`** (optional): a structure, for example from `parse()`, to search instead of the set's own.
- **`fn`** is a method, constructor or function returned by one of the functions above.
- **`isFinal`** is `true` (only `final`, or `const` in JavaScript), `false` (only non-final) or `undefined` (both).
- **`kind`** is `'if'`, `'for'`, `'foreach'`, `'while'`, `'do-while'`, `'switch'`, `'try'`, `'loop'`, or an array of these. `'for'` also matches for-each loops, and `'loop'` matches every loop. `else if` / `elif` count as `if`. Python's `for` is a `'foreach'`, and `match` is a `'switch'`.

Filters (`undefined`, `null` and `'*'` match anything):

| Filter              | Syntax                                                                                          |
| ------------------- | ----------------------------------------------------------------------------------------------- |
| `name`              | `'hello'`, a `RegExp`, or an array of alternatives                                             |
| `type`/`returnType` | `'int'`, `'String[]'`, `'List<String>'`, a `RegExp`, or an array of alternatives. Whitespace is ignored. `'String'` also matches `java.lang.String`. Code without types (JavaScript, unannotated Python) only matches `'*'`. |
| `params`            | One type filter per parameter, and the count must match: `['*', 'int']`. `[]` means no parameters. Use an array of such lists for alternatives: `[['double', 'int'], ['int', 'int']]`. A position can list alternatives too: `['*', ['int', 'long']]`. Varargs are arrays (`int...` → `'int[]'`). |
| `modifiers`         | All listed modifiers must be present, in any order, and others are allowed: `['public', 'static']` or `'public static'`. `'!static'` forbids a modifier. Use an array of lists for alternatives: `[['public'], ['private']]`. |

```javascript
const java = testManager.java
const cl = java.findClass('Foo')
java.findMethod(cl, 'hello')                                  // * * hello(*)
java.findMethod(cl, 'hello', ['double', 'int'])               // * * hello(double a, int b)
java.findMethod(cl, 'hello', ['*', 'int'], ['double', 'int']) // * double|int hello(* a, int b)
java.findMethod(cl, 'hello', ['*', 'int'], 'int', [['public'], ['private']])
java.findConstructor(cl, [], ['public'])
java.findAttribute(cl, 'count', 'int', ['private', '!static'])

const hello = java.findMethod(cl, 'hello', ['double', 'int'])
java.findLocalVariable(hello, 'sum', 'int', false)            // non-final int sum
java.hasControlStructure(hello, 'for')                        // a for or for-each loop
java.hasControlStructure(hello, ['while', 'do-while'])
java.findControlStructures(hello, 'loop').length              // number of loops

testManager.python.findFunction('area', ['float'], 'float')   // def area(r: float) -> float
testManager.javascript.findMethod('Animal', 'speak', [])      // speak() in class Animal
```

#### Returned objects

The objects are the same for every language and source. Objects from the AST also have the raw node as `node`. All objects have `pos` (and most have `endPos`), the character offsets in the source. For the AST that is the compiled source, for the parsers the joined code blocks.

| Object           | Fields                                                                                                   |
| ---------------- | -------------------------------------------------------------------------------------------------------- |
| Class            | `kind` (`class`, `interface`, `enum`, `record`, `annotation_type`), `name`, `qualifiedName`, `package`, `modifiers`, `typeParameters`, `extends`, `implements`, `outerClass`, `methods`, `constructors`, `attributes`, `classes`, `signature` |
| Method, Function | `kind` (`method`, `constructor` or `function`), `name`, `className`, `modifiers`, `returnType` (`null` for constructors and untyped code), `parameters` (`[{ name, type, modifiers }]`), `parameterTypes`, `typeParameters`, `throws`, `hasBody`, `localVariables`, `controlStructures`, `signature` (e.g. `public static double hello(double a, int b)`) |
| Attribute        | `kind` (`attribute`), `name`, `className` (`null` at module level), `modifiers`, `type`, `hasInitializer`, `signature` |
| LocalVariable    | `kind` (`local`), `name`, `type`, `modifiers`, `isFinal`, `hasInitializer`                                |
| ControlStructure | `kind`, `pos`                                                                                            |

Language details:

- **Java.** Only what is written in the source is there. There is no default constructor and there are no implicit modifiers (for example, interface methods are not marked `public`). Modifiers come in a fixed order (`static public` becomes `['public', 'static']`), and the modifier filters ignore order anyway. Enum constants are attributes of their enum with the type of the enum and the modifiers `public static final`. Record components are `private final` attributes. Local variables include `for`/for-each variables, `catch` parameters and `try` resources. `var` has the type `'var'`. Lambda parameters and code in local or anonymous classes are not counted.
- **JavaScript.** There are no types, so every type is `null`. Class members are `public`, and `#name` members are `private` (under the name without `#`). Other modifiers are `static`, `async`, `get`, `set` and `generator`. A class field holding an arrow function is listed as a method. `this.x = …` assignments in methods are listed as attributes. `const`/`let`/`var` show up as modifiers of globals and local variables, and `const` counts as final. Rest parameters have the modifier `rest`. Module-level functions include `function` declarations and functions assigned to `const`/`let`/`var`.
- **Python.** Types come from type hints, and are `null` without them. The first parameter (`self`/`cls`) is not in `parameters` (it's in `receiver`), except for `@staticmethod` methods. `__init__` is the constructor. Decorators become modifiers: `@staticmethod` → `static`, `@classmethod` → `classmethod`, `@property` → `property`, `@abstractmethod` → `abstract`. Names give the visibility: `public`, `_x` → `protected`, `__x` → `private`. Class-level variables are `static` attributes. `self.x = …` in methods are instance attributes. `*args`/`**kwargs` have the modifiers `varargs`/`kwargs`. A local variable annotated with `Final` counts as final. The base classes are in `implements`, and the first one is also in `extends`.

```javascript
testManager.registerCallback((txt, json, ast) => {
    const java = testManager.java
    const area = java.findMethod('Circle', 'area', [], 'double', ['public', '!static'])
    return [
        { ok: !!java.findClass('Circle'), text: 'Class Circle exists' },
        {
            ok: !!area,
            text: 'public double area()',
            sub: [{ ok: java.hasControlStructure(area, 'loop') === false, text: 'no loop needed' }],
        },
    ]
})
```

## Examples

### Evaluating the output

```javascript
export default {
    setupDOM() {
        testManager.registerCallback((txt, json, ast) => [
            { ok: txt.trim() !== '', text: 'Prints something', badge: 'out' },
            {
                ok: txt.includes('Hello'),
                text: 'Says hello',
                sub: [{ ok: txt.trim() === 'Hello World!', text: 'Exact output', badge: 'all' }],
            },
        ])
    },
    update(txt, json) {
        return txt
    },
}
```

### Running a test only if the method exists

The source parsers work before the run, so they can decide which test code to enable. A solution block is often only part of a class, so its methods may be parsed as module-level functions. Check both:

```javascript
export default {
    alterCodeBeforeRun(code) {
        const java = testManager.java
        const tests = code.filter((c) => c.type === 'hidden').at(-1)
        const solution = java.parse(code.filter((c) => c.type === 'solution'))
        const hasMethod =
            java
                .findClasses('*', undefined, solution)
                .some((cl) => java.findMethod(cl, 'randomColor', [], 'int', 'static')) ||
            !!java.findFunction('randomColor', [], 'int', 'static', solution)

        testManager.setTestCodeEnabled('randomColor', hasMethod, tests)
    },
    update(txt, json) {},
}
```

The quilt example (`public/examples/quilt`) uses this approach to enable its tests.
