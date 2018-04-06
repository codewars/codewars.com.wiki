This page lists kata affected by [the changes in the new runner](https://github.com/Codewars/codewars.com/issues/1336).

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

- [ ] [80's Kids #3: Punky Brewster's Socks](https://codewars.com/kata/5662292ee7e2da24e900012f)
  - NameError: global name 'get_socks' is not defined (setup.py)
  - don't reference solution code from setup. make the utility function take as argument
- [ ] [Algebraic string](https://codewars.com/kata/5759513c94aba6a30900094d)
  - `NameError: name '__randexp__' is not defined`
  - change to `randexp__`
- [ ] [Count Connectivity Components](https://codewars.com/kata/5856f3ecf37aec45e6000091)
  - NameError: global name 'randrange' is not defined
  - add imports
- [ ] [Count the Domain Names](https://codewars.com/kata/595120ac5afb2e5c1d000001)
  - NameError: name '_' is not defined
- [ ] [Data mining #2](https://codewars.com/kata/591748b3f014a2593d0000d9)
  - NameError: name '_polynom' is not defined
- [ ] [Did you mean ...?](https://codewars.com/kata/5259510fc76e59579e0009d4)
  - NameError: global name 'words' is not defined
  - Avoid using global name defined in fixture from solution
- [ ] [Esolang Interpreters #2 - Custom Smallfuck Interpreter](https://codewars.com/kata/58678d29dbca9a68d80000d7)
  - NameError: name 'random' is not defined
  - add imports
- [ ] [Exception Handling (with restrictions)](https://codewars.com/kata/586fa9ddc66d18e2e10000ce)
  - `NameError: name '__CALLS__' is not defined`
- [ ] [Find a Bunch of Common Elements of Two Lists in a Certain Range](https://codewars.com/kata/58161c5ac7e37d17fc00002f)
  - NameError: global name 'rng' is not defined
- [ ] [Find the missed number](https://codewars.com/kata/5a1d86dbba2a142e040000ee)
  - NameError: name '_int' is not defined
- [ ] [First order  Chebyshev polynomials](https://codewars.com/kata/58a2ff40e7841f82b600010a)
  - NameError: name 'np' is not defined
  - add imports
- [ ] [Food combinations](https://codewars.com/kata/565f448e6e0190b0a40000cc)
  - NameError: global name 'actually_really_good' is not defined
- [ ] [Generating Numbers From Prime Factors I](https://codewars.com/kata/58f9f9f58b33d1b9cf00019d)
  - NameError: name 'limit' is not defined
- [ ] [Guess the secret integer (binary search)](https://codewars.com/kata/5749b2fc8bf8b6fbd3001ff3)
  - NameError: name 'guess_bot' is not defined
- [ ] [Guess Who?](https://codewars.com/kata/58b2c5de4cf8b90723000051)
  - NameError: name 'GuessWho2' is not defined
- [ ] [Implement Classes by using Functions](https://codewars.com/kata/59a6f0d3589d2a112700000e)
  - NameError: name '_class' is not defined
- [ ] [Jumble words](https://codewars.com/kata/589b30ddcf7d024850000089)
  - NameError: name 'jumble' is not defined
- [ ] [Keyword Cipher Helper](https://codewars.com/kata/535c1c80cdbf5011e600030f)
  - NameError: name 'abc' is not defined
- [x] ~~[Largest 5 digit number in a series](https://codewars.com/kata/51675d17e0c1bed195000001)~~ **Resolved**
- [ ] [Learning Remote Control](https://codewars.com/kata/56c4a2c803a14dd036000976)
  - NameError: name 'on_start_learning_mode' is not defined
- [ ] [Let's Play Darts: Beat The Power!](https://codewars.com/kata/58756f1054486312c5000a64)
  - NameError: name 'get_coordinates' is not defined
  - don't use global defined in solution/fixture from preloaded
- [ ] [Linked Lists - Front Back Split](https://codewars.com/kata/55e1d2ba1a3229674d000037)
  - NameError: name 'Node' is not defined
  - don't use global defined in solution/fixture from preloaded
- [ ] [Linked Lists - Shuffle Merge](https://codewars.com/kata/55e5253dcd20f821c400008e)
  - NameError: name 'Node' is not defined
  - don't use global defined in solution/fixture from preloaded
- [ ] [Linked Lists - Sorted Insert](https://codewars.com/kata/55cc33e97259667a08000044)
  - NameError: name 'Node' is not defined
  - don't use global defined in solution/fixture from preloaded
- [ ] [Linked Lists - Sorted Merge](https://codewars.com/kata/55e5d31bf7ca1e44980000a7)
  - NameError: name 'Node' is not defined
  - don't use global defined in solution/fixture from preloaded
- [ ] [List of pairs instead of dictionary](https://codewars.com/kata/56fba2a707cff40aa800078a)
  - NameError: global name 'fill' is not defined
- [ ] [Minutes to Midnight](https://codewars.com/kata/58528e9e22555d8d33000163)
  - NameError: name 'datetime' is not defined
- [ ] [Pirates!! Time to Plunder -  Don't spoil the  Spoils](https://codewars.com/kata/57e2d5f473aa6a476b0000fe)
  - NameError: name 'crew' is not defined
- [ ] [Prime ant](https://codewars.com/kata/5a2c084ab6cfd7f0840000e4)
  - NameError: name '_div' is not defined
- [ ] [Program hangs!](https://codewars.com/kata/55f9439929875c58a500007a)
  - NameError: name 'wrap_mystery' is not defined
- [ ] [Querysets](https://codewars.com/kata/572a03a8ca1f70a005000b84)
  - NameError: global name 'ResultSet' is not defined
- [ ] [Replace With Alphabet Position](https://codewars.com/kata/546f922b54af40e1e90001da)
  - NameError: name 'string' is not defined
- [ ] [Simple  division](https://codewars.com/kata/59ec2d112332430ce9000005)
  - NameError: name 'gcd' is not defined
- [ ] [Simple Fun #198: Cake Slice](https://codewars.com/kata/58c8a41bedb423240a000007)
  - NameError: name 'cake_slice' is not defined
- [ ] [Simultaneous Equations - Three Variables](https://codewars.com/kata/59280c056d6c5a74ca000149)
  - NameError: name 'randint' is not defined
- [ ] [The 'if' function](https://codewars.com/kata/54147087d5c2ebe4f1000805)
  - NameError: name '_if' is not defined
- [ ] [Thinkful - Number Drills: Quadratic formula](https://codewars.com/kata/58635f1b2489549be50003f1)
  - NameError: name 'quadratic_formula' is not defined
- [ ] [To BrainFuck Transpiler](https://codewars.com/kata/59f9cad032b8b91e12000035)
  - `NameError: name '__BF__' is not defined`
- [ ] [Triangle type](https://codewars.com/kata/53907ac3cd51b69f790006c5)
  - `NameError: name '__tt__' is not defined`
- [ ] [What is my name score? #1](https://codewars.com/kata/576a29ab726f4bba4b000bb1)
  - `NameError: name 'alpha' is not defined`

---

- [ ] [Algebraic Lists](https://codewars.com/kata/529a92d9aba78c356b000353)
  - This one is odd. Solution is not valid Python by itself.
  - Preloaded code declares class and the solution is expected to add method to it, by writing methods indented 2 spaces.

Preloaded
```python
class Cons:
  def __init__(self, head, tail):
    self.head = head
    self.tail = tail
    
  def to_array(self):
    return [self.head] + (self.tail.to_array() if self.tail is not None else [])
```
Initial Solution
```python
  @classmethod
  def from_array(cls, arr):
    #TODO: convert a Python list to an algebraic list.
    pass
  
  def filter(self, fn):
    #TODO: construct new algebraic list containing only elements
    #      that satisfy the predicate.
    pass
  
  def map(self, fn):
    #TODO: construct a new algebraic list containing all elements
    #      resulting from applying the mapper function to a list.
    pass
```

---

- [ ] [Test's results](https://codewars.com/kata/599db0a227ca9f294b0000c8)
  - the name of the function is `test` and conflicts with the test framework (`test = Test = __import__('cw-2')`) causing `'module' object is not callable`

---

- [x] ~~[15x15 Nonogram Solver](https://codewars.com/kata/5a5072a6145c46568800004d)~~ **Resolved**
- [x] ~~[Array element parity](https://codewars.com/kata/5a092d9e46d843b9db000064)~~ **Resolved**
- [x] ~~[Bin to Hex and back](https://codewars.com/kata/55d1b0782aa1152115000037)~~ **Resolved**
- [x] ~~[CIS 122  #2 Simple Input](https://codewars.com/kata/55ceadf20f7ff25be1000026)~~ **Resolved**
- [x] ~~[CIS 122 #1 Simple Printing](https://codewars.com/kata/55cd156ead636caae3000099)~~ **Resolved**
- [x] ~~[CIS 122 #10 Object Properties](https://codewars.com/kata/55f5de649371ec7f80000063)~~ **Resolved**
- [x] ~~[CIS 122 #11 Private Properties and Methods](https://codewars.com/kata/55f5f629704b7041b800001f)~~ **Resolved**
- [x] ~~[CIS 122 #12 Constructors](https://codewars.com/kata/55f6200006a7c854a0000093)~~ **Resolved**
- [x] ~~[CIS 122 #3 Simple Operations](https://codewars.com/kata/55e2279fe6beae2d3700007b)~~ **Resolved**
- [x] ~~[CIS 122 #4 Modules and Parameters](https://codewars.com/kata/55e8ec4f6e59675b2f0000f7)~~ **Resolved**
- [x] ~~[CIS 122 #5 Functions and Return Values](https://codewars.com/kata/55ea0bbbf6d229c1c90000ff)~~ **Resolved**
- [x] ~~[CIS 122 #6 Selection](https://codewars.com/kata/55eb511767a9e66a5900005b)~~ **Resolved**
- [x] ~~[CIS 122 #7 Repetition](https://codewars.com/kata/55eba75a742310010400005f)~~ **Resolved**
- [x] ~~[CIS 122 #8 Input Validation](https://codewars.com/kata/55edf0b81cda99e1ea00007f)~~ **Resolved**
  - Also fixed another issue which made the kata unsolvable
- [x] ~~[CIS 122 #9 Arrays](https://codewars.com/kata/55ee31aa0bfe247cbe000046)~~ **Resolved**
- [x] ~~[Coin Flipper](https://codewars.com/kata/5847359784f3e66bd700000b)~~ **Retired**
- [x] ~~[Convert between radians and degrees](https://codewars.com/kata/544e2c60908f2da03600022a)~~ **Resolved**
- [x] ~~[Create a House Cleaning Rota](https://codewars.com/kata/56c89644b2f1981874000046)~~ **Resolved**
- [x] ~~[Insane Circular Limited Sums](https://codewars.com/kata/59953009d65a278783000062)~~ **Resolved**
- [x] ~~[Insane Permutation Promenade (from AoC 2017 Day 16)](https://codewars.com/kata/5a45edc4d39ec5632000003f)~~ **Resolved**
- [x] ~~[Linked Lists - Alternating Split](https://codewars.com/kata/55dd5386575839a74f0000a9)~~ **Resolved**
- [x] ~~[Linked Lists - Append](https://codewars.com/kata/55d17ddd6d7868493e000074)~~ **Resolved**
- [x] ~~[Linked Lists - Get Nth Node](https://codewars.com/kata/55befc42bfe4d13ab1000007)~~ **Resolved**
- [x] ~~[Linked Lists - Insert Nth Node](https://codewars.com/kata/55cacc3039607536c6000081)~~ **Resolved**
- [x] ~~[Linked Lists - Insert Sort](https://codewars.com/kata/55d0c7ee7c0d30a12b000045)~~ **Resolved**
- [x] ~~[Linked Lists - Iterative Reverse](https://codewars.com/kata/55e72695870aae78c4000026)~~ **Resolved**
- [x] ~~[Linked Lists - Length & Count](https://codewars.com/kata/55beec7dd347078289000021)~~ **Resolved**
- [x] ~~[Linked Lists - Merge Sort](https://codewars.com/kata/55e5fa3501fd9c3f4d000050)~~ **Resolved**
- [x] ~~[Linked Lists - Move Node](https://codewars.com/kata/55da347204760ba494000038)~~ **Resolved**
- [x] ~~[Linked Lists - Move Node In-place](https://codewars.com/kata/55e1ecd8758018ba6b000001)~~ **Resolved**
- [x] ~~[Linked Lists - Recursive Reverse](https://codewars.com/kata/55e725b930957a038a000042)~~ **Resolved**
- [x] ~~[Linked Lists - Remove Duplicates](https://codewars.com/kata/55d9f257d60c5fd98d00001b)~~ **Resolved**
- [x] ~~[Linked Lists - Sorted Intersect](https://codewars.com/kata/55e67e44bf97fa66900000a0)~~ **Resolved**
- [x] ~~[Quick sorting algorithm](https://codewars.com/kata/5a9fd22efd8c0610bd00019e)~~ **Resolved**
- [x] ~~[Return 1, 2, 3 randomly](https://codewars.com/kata/593e84f16e836ca9a9000054)~~ **Resolved**
  - ~~don't disable import~~ Allow `cw-2`, `setup`, `solution` as exceptions
- [x] ~~[Computing the complex logarithm function](https://codewars.com/kata/590ba2baf06c49595f0000a0)~~ **Resolved**

## Clojure

Preloaded code for Clojure requires namespace now.
The following 4 kata needs to be updated.

- [x] ~~[Batman Quotes](https://codewars.com/kata/551614eb77dd9ee37100003e)~~ **Resolved**
- [x] ~~[Parse HTML/CSS Colors](https://codewars.com/kata/58b57ae2724e3c63df000006)~~ **Resolved**
- [x] ~~[Square into Squares. Protect trees!](https://codewars.com/kata/54eb33e5bc1a25440d000891)~~ **Resolved**
- [x] ~~[Two fighters, one winner.](https://codewars.com/kata/577bd8d4ae2807c64b00045b)~~ **Resolved**

### Packages

The following packages are not installed at the moment.

- https://github.com/clojure/core.match
- https://github.com/clojure/math.combinatorics

The follwoing kata are affected:

- [ ] [Function Composition](https://codewars.com/kata/5421c6a2dda52688f6000af8)
- [x] ~~[Phonewords](https://codewars.com/kata/584219caa87f764712000016)~~ **WONTFIX** because the Clojure version is not even half-finished

## Java

- [x] ~~[Hack-22](https://codewars.com/kata/5510caecaacf801f820002ac)~~ **Resolved**
  - `"/usr/lib/jvm/java-8-oracle/lib/tools.jar"` doesn't exist any more. Change to `"/usr/lib/jvm/default-jvm/lib/tools.jar"`

## JavaScript

The following emits warnings. Should be fixed by following the warning message.

- [x] ~~[Help Mr... Dr. Strange to bargain!](https://codewars.com/kata/58278683932d0cb06000008f)~~ **Resolved**
- [x] ~~[Image Processing](https://codewars.com/kata/5239078120eeabe18f0000da)~~ **Resolved**

### Node.js (6.x) `canvas` package

[node-canvas](https://github.com/Automattic/node-canvas) is not installed at the moment.
This package requires native dependencies and need more time to be looked into.
So the following kata will be broken until this is resolved.

- [ ] [Ascii Art Generator](https://codewars.com/kata/59276216356e51478900005b)
- [ ] [Canvas Fun #1: Draw Lines](https://codewars.com/kata/5928da5f1fad49c34d00013a)
- [ ] [Canvas Fun #2: Draw Rectangles](https://codewars.com/kata/592993301fad491f26000072)
- [ ] [Canvas Fun #3: Draw Screen Unlock Pattern](https://codewars.com/kata/5a7baed40136a177b300001c)
- [ ] [Canvas Fun #4: Warning! Traffic Light Ahead!](https://codewars.com/kata/5a7e4e3a5084d7a75d0000b4)
- [ ] [Canvas Fun #5: Count The Smiling Face](https://codewars.com/kata/5a81041cfd8c06b403000099)

Also, this package never worked on Node 8 because it's compiled against Node 6.
```
Error: The module '/runner/node_modules/canvas/build/Release/canvas.node'
was compiled against a different Node.js version using
NODE_MODULE_VERSION 48. This version of Node.js requires
NODE_MODULE_VERSION 57. Please try re-compiling or re-installing the module.
```

### Node.js (6.x) `web3` package

Having some issues installing `1.0.0-beta.22`:
```
error Couldn't find package "web3-core-promiEvent" on the "npm" registry.
```

So following kata won't work at the moment:

- [ ] [Retrieve Ether Balance](https://codewars.com/kata/59b85549afcda2beb80000ab)
- [ ] [Where did my Ether go?](https://codewars.com/kata/59b98874460387687a0000af)


## Rust

The following emits warnings. Should be fixed by following the warning message.

- [x] ~~[Easy Cyclist's Training](https://codewars.com/kata/5879f95892074d769f000272)~~ **Resolved**
- [x] ~~[Getting along with Integer Partitions](https://codewars.com/kata/55cf3b567fc0e02b0b00000b)~~ **Resolved**
- [X] ~~[String destroyer (plus extra credit)](https://codewars.com/kata/5872637c2eefcb1216000081)~~ **Resolved**
- [x] ~~[Tiny Three-Pass Compiler](https://codewars.com/kata/5265b0885fda8eac5900093b)~~ **Resolved**

## Haskell

The following emits warnings. Should be fixed by following the warning message.

- [x] ~~[Wind component calculation](https://codewars.com/kata/542c1a6b25808b0e2600017c)~~ **Resolved**
  - Module `Test.Hspec.HUnit' is deprecated	use "Test.Hspec.Contrib.HUnit"`: `Test.Hspec.Contrib.HUnit` is not available but deleting the whole `import` statement seems to work fine

## Swift

The following emits warnings. Should be fixed by following the warning message.

- [x] ~~[Assembler interpreter (part II)](https://codewars.com/kata/58e61f3d8ff24f774400002c)~~ **Resolved**
- [x] ~~[Basic Encryption](https://codewars.com/kata/5862fb364f7ab46270000078)~~ **Resolved**