### Strict mode and `arguments.callee`

`arguments.callee` should not be used even if it succeeds (which happens in user solution), because it doesn't work in strict mode and the test fixture runs in strict mode.

`arguments.callee.caller` can be replaced by using named functions `f` and then access `f.caller`. Getters cannot have a function name, so `Object.defineProperty` should be used instead. Note that the use of `Function.caller` is *still* extremely discouraged since it is deprecated, and it doesn't work in strict mode either.

### Native `BigInt`s in Node

Native `BigInt`s are available in Node 10.x. JS versions of all BigInt katas (arithmetic operations to numbers represented as strings) should be **removed** once Node 8.x is deprecated in the future.

Though they should've been removed already anyway since `bignumber.js` is installed in the environment, which means `require` would have to be disabled. Which does nothing anyway because people can just copy the entire minified source code from the `bignumber.js` repo into their solution, and things go out of hand very quickly with this.

---

Let's start by deprecating Node 6.x.

The following kata does not have 8.x/10.x supported. Some of these can be retired if it's not possible (or not worth the effort) to fix.

1. ~~[Algebraic Data Types](https://www.codewars.com/kata/546d245dddbcbd291c00106e/javascript)~~ _Should be **retired** because Church numbers have already been done too many times. Moreover, the restrictions in the kata (no use of arithmetic operators) isn't working._
1. [Anakin's Colorful Protocol Droids](https://www.codewars.com/kata/562086bbaacc2b4d13000047/javascript)
    - Relies on specific version of Babel that no longer exists
    - Preloaded defines `Droid` constructor function, solution defines its methods
1. ~~[Fast Stats on an Array](https://www.codewars.com/kata/5240e3a98d333f81950001ad/javascript)~~ _Should be **retired** because it is made obsolete by ES6's addition of `Proxy`_
1. [Green Glass Roof- Puzzles #6](https://www.codewars.com/kata/564bf0d0121a3e4116000070/javascript)
    - `SyntaxError: Unexpected token (`
1. ~~[Helper Functions and Recursion - Factorials, Permutations and Combinations](https://www.codewars.com/kata/56f7996c5d7c121fd6000511/javascript)~~ _Should be **retired** because it's a duplicate of 3 existing katas ([this](https://www.codewars.com/kata/factorial), [this](https://www.codewars.com/kata/permutations) and [this](https://www.codewars.com/kata/combinations/)), and the recursion check can never be realized in JS_
1. [Implement Debounce](https://www.codewars.com/kata/5841bfd463b25e48ee000037/javascript)
    - Overrides `require`
1. ~~[Shorten Me: Array Declaration I (Console)](https://www.codewars.com/kata/5a54a692d8e145bc7100000e/javascript)~~ _Should be **retired** because the requirement itself is coupled to the specific Node version (it's the property key list of Node 6.x's `console` implementation), there is no point maintaining compatibility for this kata_
1. ~~[Token passing - Hack this code #2](https://www.codewars.com/kata/56f0b3b449cd0c9432001ecf/javascript)~~ _Should be **retired** because it does not conform to beta kata standard: the task is unspecified, with kata author insisting that, paraphrased, "it is the puzzle of the kata"._
1. ~~[Type Aware - Advanced Test Fixture #1](https://www.codewars.com/kata/564b9e311ab574ebaf000032/javascript)~~ _Should be **retired** because the test suite is reinventing the testing framework in an extremely hacky, fragile and hostile way._