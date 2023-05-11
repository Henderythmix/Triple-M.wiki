Did you feel limited with the number of commands you can work with? did you want to create blocks that automate some of the components like a card that you can just fill in the information for? This is where the *Macros* come in, and here's how to do it.

- create a file in your directory you are building from called `chunks.js` ~~to be renamed~~
- in the file, add `import { MMM } from "triple-m/lip/transpiler"`
- create a function and assign it directly to `module.exports`

Example:
```js
import { MMM } from "triple-m/lib/transpiler"

module.exports = function() {
    MMM.createMacro("SUPERMACRO", (args) => {
        // I agree this isn't practical, but this is an example of what you could do
        return {output: `<div><div><div>${args[1]}</div></div></div>`}
    }
}
```
and then whenever you want to call the macro, you just have to add to your .mmm file `SUPERMACRO args[1]` with args[1] being replaced with whatever
 
# MMM

MMM is a namespace containing all the components you can have access to in the package.

Object | Type | Description
---|---|---
TranspileResponese | interface | The response for every function used in the compiler
Macro | interface | The datatype that is inserted into the list of macros for compiling
CreateMacro | function | The function you use to add macros to the compile process
TranspileLine | function -> TranspileResponse | Takes a single line of MMM and converts it into HTML
TranspileFull | function -> TranspileResponse | Takes a script of MMM, and converts it into HTML