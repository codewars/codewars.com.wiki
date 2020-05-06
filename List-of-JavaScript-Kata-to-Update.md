### Strict mode and `arguments.callee`

`arguments.callee` should not be used even if it succeeds (which happens in user solution), because it doesn't work in strict mode and the test fixture runs in strict mode.

`arguments.callee.caller` should be replaced by using named functions `FunctionName` and then access `{FunctionName}.caller`. Getters cannot have a function name, so `Object.defineProperty` should be used instead. Note that the use of `Function.caller` is *still* extremely discouraged since it is deprecated, and it doesn't work in strict mode either.

---

Let's start by deprecating Node 6.x.

The following kata does not have 8.x/10.x supported. Some of these can be retired if it's not possible (or not worth the effort) to fix.

1. [Algebraic Data Types](https://www.codewars.com/kata/546d245dddbcbd291c00106e/javascript)
    - `RangeError: Maximum call stack size exceeded`
1. [Anakin's Colorful Protocol Droids](https://www.codewars.com/kata/562086bbaacc2b4d13000047/javascript)
    - Relies on specific version of Babel that no longer exists
    - Preloaded defines `Droid` constructor function, solution defines its methods
1. [Currying vs. Partial Application](https://www.codewars.com/kata/53cf7e37e9876c35a60002c9/javascript)
    - Preloaded defines `Function.prototype.bind` to throw error.
1. [Don't rely on luck HARDCORE](https://www.codewars.com/kata/54f6e7a62e2c167e29000112/javascript)
    - `TypeError: describe is not a function`
    - Relies on how files are concatenated by the runner. Test starts with the following lines:
      ```javascript
      myguess=guess;
      describe=anticheatqwru9124808124.describe;
      it=anticheatqwru9124808124.it;
      })();
      ```
1. [Fast Stats on an Array](https://www.codewars.com/kata/5240e3a98d333f81950001ad/javascript)
    - `TypeError: Cannot delete property '3' of [object Object]`
1. [Find the hidden object](https://www.codewars.com/kata/56a02ed89fc5c7dc3600003b/javascript)
    - `TypeError: Cannot read property 'message' of undefined`
    - No sample tests
1. [Green Glass Roof- Puzzles #6](https://www.codewars.com/kata/564bf0d0121a3e4116000070/javascript)
    - `SyntaxError: Unexpected token (`
1. [Helper Functions and Recursion - Factorials, Permutations and Combinations](https://www.codewars.com/kata/56f7996c5d7c121fd6000511/javascript)
    - `Oops, it seems that you have not used recursion in your function.  Please try again.`
1. [Implement Debounce](https://www.codewars.com/kata/5841bfd463b25e48ee000037/javascript)
    - Overrides `require`
1. [Insert into xml object - xml #3](https://www.codewars.com/kata/56cf504761603455580012ab/javascript)
    - Random tests are failing
1. [Lists and Objects - Top Trump Optimizer](https://www.codewars.com/kata/56a103884e10643fa5000003/javascript)
    - `TypeError: compose is not a function`
1. ~~[ONE ONe One one](https://www.codewars.com/kata/588ac50727eb94c87700001f/javascript)~~ _Should be **retired** because the kata relies on an optimization specific for Node 6._
    - Timeouts
1. [Parse all my XML please - Angular #1](https://www.codewars.com/kata/56d3a1413323a852590000df/javascript)
    - `TypeError: Cannot read property 'player1' of undefined`
1. [Shorten Me: Array Declaration I (Console)](https://www.codewars.com/kata/5a54a692d8e145bc7100000e/javascript)
    - Test fails
1. ~~[Token passing - Hack this code #2](https://www.codewars.com/kata/56f0b3b449cd0c9432001ecf/javascript)~~ _Should be **retired** because it does not conform to beta kata standard: the task is unspecified, with kata author insisting that, paraphrased, "it is the puzzle of the kata"._
1. ~~[Type Aware - Advanced Test Fixture #1](https://www.codewars.com/kata/564b9e311ab574ebaf000032/javascript)~~ _Should be **retired** because the test suite is reinventing the testing framework in an extremely hacky, fragile and hostile way._