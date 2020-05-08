### Strict mode and `arguments.callee`

`arguments.callee` should not be used even if it succeeds (which happens in user solution), because it doesn't work in strict mode and the test fixture runs in strict mode.

`arguments.callee.caller` can be replaced by using named functions `f` and then access `f.caller`. Getters cannot have a function name, so `Object.defineProperty` should be used instead. Note that the use of `Function.caller` is *still* extremely discouraged since it is deprecated, and it doesn't work in strict mode either.

### Native `BigInt`s in Node

Native `BigInt`s are available in Node 10.x. JS versions of all BigInt katas (arithmetic operations to numbers represented as strings) should be **removed** once Node 8.x is deprecated in the future.

Though they should've been removed already anyway since `bignumber.js` is installed in the environment, which means `require` would have to be disabled. Which does nothing anyway because people can just copy the entire minified source code from the `bignumber.js` repo into their solution, and things go out of hand very quickly with this.

---

Let's start by deprecating Node 6.x.

The following kata does not have 8.x/10.x supported. Some of these can be retired if it's not possible (or not worth the effort) to fix.

1. [Anakin's Colorful Protocol Droids](https://www.codewars.com/kata/562086bbaacc2b4d13000047/javascript)
    - Relies on specific version of Babel that no longer exists
    - Preloaded defines `Droid` constructor function, solution defines its methods
