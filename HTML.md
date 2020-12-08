# HTML Components

## `codeblockseditor` or `codeblocks`-Element
The main HTML-Element for a CodeBlock-Entity. `<codeblockseditor></codeblockseditor>` or `<div codeblockseditor></div>` will generate the editor view, while `<codeblocks></codeblocks>` or `<div codeblocks></div>` switches to the presentation view. Bith share the same set of configuration attributes and sub-elements.

### Attributes
The following attributes are currently supported:
* `data-compiler` (default:**javascript**): Select the language you will use. Some languages are executable, meaning we can compile the code inside the browser and run the code. The choice of language will determine available compilers as well as the selected syntax-highlighting engine. Supported Languages are:
    * *java* [executable]
    * **javascript** [executable]
    * *python* [executable]
    * *c*, *c++* or *c#*
    * *css* or *html*
    * *fortran*
    * *glsl* [executable]
    * *perl*
    * *php*
    * *python*
    * *R*
* `data-compiler-version`(default:depends on selected language): The compiler-version. For backward compatibility the system includes versions compilers. Large, and potentially breaking compiler updates will introduce a new version. Thus the default and available versions may be different for the supported languages. Different compiler-version may also support different **Runner-Features**. Available versions are (default in bold):
    * java
        * 001 [None]: Slow but best compatible with regular desktop java. Based on Dopio. 
        * **100** [Argument-Passing, User-Termination]: Faster compile times, behaves different to desktop java (ie. no IndexOutOfBounds Exceptions, No Scanners...). 
        * 101 [Argument-Passing, User-Termination, Message-Passing, Persistent-Arguments]: Same as v100, but includes `de.lgdv`-Namespace as well as minor fixes
    * javascript
        * 100 [None]
        * **101** [Continuous-Compilation, Argument-Passing, Persistent-Arguments, User-Termination]: Handles output-length restrictions differently.
    * python
        * 100 [None]
        * 101 [Continuous-Compilation, User-Termination]
    * glsl
        * 100 [None]