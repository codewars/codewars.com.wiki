This page lists kata affected by [the changes in the new runner](https://github.com/Codewars/codewars.com/issues/1336).

## Clojure

### Packages

The following packages are not installed at the moment.

- https://github.com/clojure/core.match
- https://github.com/clojure/math.combinatorics

The follwoing kata are affected:

- [ ] [Function Composition](https://codewars.com/kata/5421c6a2dda52688f6000af8)
- [x] ~~[Phonewords](https://codewars.com/kata/584219caa87f764712000016)~~ **WONTFIX** because the Clojure version is not even half-finished

## Python

The following are affected by the change to avoid concatenation.

Main causes are:
- using variables with leading underscore across boundaries
  - using `_foo` declared in preloaded from test
- using global variables declared in test from setup or solution
  - globals in preloaded are accessible from solution and tests, globals in solution are accessible from tests, but not the other way around
- solution missing import statement
  - worked when concatenated because the test contains required import statements

---

- [ ] [Exception Handling (with restrictions)](https://codewars.com/kata/586fa9ddc66d18e2e10000ce)
  - `NameError: name '__CALLS__' is not defined`
- [ ] [Let's Play Darts: Beat The Power!](https://codewars.com/kata/58756f1054486312c5000a64)
  - NameError: name 'get_coordinates' is not defined
  - don't use global defined in solution/fixture from preloaded
  - Only 3 solutions
- [ ] [Recursive reverse string](https://www.codewars.com/kata/536a9f94021a76ef0f00052f)
  - Allows non-recursive solution
  - `reverse` (the solution) used to get reassigned to a wrapper that keeps track of function calls. This no longer works since the recursive call reference the original.

#### In Beta

- [ ] [Implement Classes by using Functions](https://codewars.com/kata/59a6f0d3589d2a112700000e)
  - NameError: name '_class' is not defined
- [ ] [Learning Remote Control](https://codewars.com/kata/56c4a2c803a14dd036000976)
  - NameError: name 'on_start_learning_mode' is not defined
- [ ] [List of pairs instead of dictionary](https://codewars.com/kata/56fba2a707cff40aa800078a)
  - NameError: global name 'fill' is not defined
- [ ] [Querysets](https://codewars.com/kata/572a03a8ca1f70a005000b84)
  - NameError: global name 'ResultSet' is not defined