### Background

Tests for Haskell GHC 7.10 and GHC 8.2 on Codewars are not compatible for historical reasons.

Tests for GHC 7.10 works by wrapping Hspec/HUnit and using patched `hspec` function to report the test results. This was very difficult to maintain, introduced unexpected behaviors, and confused users because `Test.Hspec` is not actually Hspec.

The new runner supports multiple language versions so we decided to clean this mess up when adding GHC 8.2 support and use Hspec as is.

### Example

Test for GHC 7.10:
```haskell
module ExampleTest where
import Test.Hspec
import Example
    
main :: IO ()
main = hspec $ do
  describe "Example" $ do
    it "add a b" $ do
      (add 1 1) `shouldBe` (2 :: Integer)
```

can be updated by making the following changes:
```haskell
module ExampleSpec where -- test module name MUST end with Spec
import Test.Hspec
import Example

spec :: Spec -- `spec` is required
spec = do
  describe "Example" $ do
    it "add a b" $ do
      (add 1 1) `shouldBe` (2 :: Integer)

main :: IO () --- optionally keep `main`
main = hspec spec
```

More work might be necessary if it depends on GHC 7.10 environment somehow.

If a kata uses `hidden` from Codewars wrapper, it needs to be rewritten using [~~`solutionShouldHide`~~`solutionShouldHideAll`](https://github.com/Codewars/hspec-codewars#solutionshouldhide) from [Test.Hspec.Codewars](https://github.com/Codewars/hspec-codewars). This needs to be imported explicitly in the test file.

### Exceptional Cases

##### Blocked by https://github.com/codewars/codewars.com/issues/2112

1. [4 By 4 Skyscrapers](https://www.codewars.com/kata/5671d975d81d6c1c87000022/haskell)
1. [Escape the Mines or die !](https://www.codewars.com/kata/5933d213cff4acb19300006c/haskell)

##### https://github.com/codewars/codewars-runner-cli/issues/655

1. [BECOME IMMORTAL](https://www.codewars.com/kata/59568be9cc15b57637000054/haskell)

##### [Multiplying numbers as strings](https://www.codewars.com/kata/55911ef14065454c75000062/haskell)  
Haskell version should be **removed** because this kata is trivial in Haskell.

##### [I Liked the SQL Better...](https://www.codewars.com/kata/53d2c97d7152a59b64001033/haskell)  
Haskell version should be **removed** because it's not even working at GHC 7.10, while GHC 8.2 gives this message:
```
src/Movies.hs:5:1: error:
    Could not find module ‘Database.Persist’
    Use -v to see a list of the files searched for.
  |
5 | import Database.Persist (insertMany)
  | ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

src/Movies.hs:6:1: error:
    Could not find module ‘Database.Persist.Sqlite’
    Use -v to see a list of the files searched for.
  |
6 | import Database.Persist.Sqlite (runSqlite, runMigration)
  | ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

src/Movies.hs:7:1: error:
    Could not find module ‘Database.Persist.TH’
    Use -v to see a list of the files searched for.
  |
7 | import Database.Persist.TH (mkPersist, mkMigrate, persistUpperCase, share, sqlSettings)
  | ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
```

### List of Kata

We have the following kata with default version set to GHC 7.10. Any help updating them will be appreciated.

1. [I love Lisp](https://www.codewars.com/kata/598a82f07bad362e1d000003/haskell)
1. [Operator Parser](https://www.codewars.com/kata/5842777813ee50ef38000020/haskell)
1. [Padovan numbers](https://www.codewars.com/kata/5803ee0ed5438edcc9000087/haskell)
1. [PaginationHelper](https://www.codewars.com/kata/515bb423de843ea99400000a/haskell)
1. [Pairs of integers from 0 to n](https://www.codewars.com/kata/588e27b7d1140d31cb000060/haskell)
1. [Palindrome chain length](https://www.codewars.com/kata/525f039017c7cd0e1a000a26/haskell)
1. [Palindrome for your Dome](https://www.codewars.com/kata/53046ceefe87e4905e00072a/haskell)
1. [Palindromic Numbers](https://www.codewars.com/kata/52a0f488852a85c723000aca/haskell)
1. [Parabolic Arc Length](https://www.codewars.com/kata/562e274ceca15ca6e70000d3/haskell)
1. [Parse float](https://www.codewars.com/kata/57a386117cb1f31890000039/haskell)
1. [Parse HTML/CSS Colors](https://www.codewars.com/kata/58b57ae2724e3c63df000006/haskell)
1. [Parse nice int from char problem](https://www.codewars.com/kata/557cd6882bfa3c8a9f0000c1/haskell)
1. [Partial Word Searching](https://www.codewars.com/kata/54b81566cd7f51408300022d/haskell)
1. [Parts of a list](https://www.codewars.com/kata/56f3a1e899b386da78000732/haskell)
1. [Pascal's Triangle](https://www.codewars.com/kata/5226eb40316b56c8d500030f/haskell)
1. [Paths in the Grid](https://www.codewars.com/kata/56a127b14d9687bba200004d/haskell)
1. [Peano and Church](https://www.codewars.com/kata/5922530af9c157651d0000aa/haskell)
1. [Peano numbers](https://www.codewars.com/kata/5779b0f0ec883247b2000117/haskell)
1. [Pentabonacci](https://www.codewars.com/kata/55c9172ee4bb15af9000005d/haskell)
1. [Penultimate](https://www.codewars.com/kata/54162d1333c02486a700011d/haskell)
1. [Perfect Number Verifier](https://www.codewars.com/kata/56a28c30d7eb6acef700004d/haskell)
1. [Perimeter of a Rectangle](https://www.codewars.com/kata/58424c2e5692f50715000080/haskell)
1. [Perimeter of squares in a rectangle](https://www.codewars.com/kata/559a28007caad2ac4e000083/haskell)
1. [Permutation  position](https://www.codewars.com/kata/57630df805fea67b290009a3/haskell)
1. [Permutations](https://www.codewars.com/kata/5993eec34f5d9f2504000051/haskell)
1. [Permutations](https://www.codewars.com/kata/5254ca2719453dcc0b00027d/haskell)
1. [Permutations and Dot Products](https://www.codewars.com/kata/5457ea88aed18536fc000a2c/haskell)
1. [Persistent Bugger.](https://www.codewars.com/kata/55bf01e5a717a0d57e0000ec/haskell)
1. [Person type - string representation](https://www.codewars.com/kata/57c9359540e302d32700013a/haskell)
1. [Pete, the baker](https://www.codewars.com/kata/525c65e51bf619685c000059/haskell)
1. [Phone Directory](https://www.codewars.com/kata/56baeae7022c16dd7400086e/haskell)
1. [PI approximation ](https://www.codewars.com/kata/550527b108b86f700000073f/haskell)
1. [Piano Kata, Part 1](https://www.codewars.com/kata/589273272fab865136000108/haskell)
1. [Pick peaks](https://www.codewars.com/kata/5279f6fe5ab7f447890006a7/haskell)
1. [Pig Atinlay](https://www.codewars.com/kata/58702c0ca44cfc50dc000245/haskell)
1. [Pizza pieces](https://www.codewars.com/kata/5551dc71101b2cf599000023/haskell)
1. [Playing on a chessboard](https://www.codewars.com/kata/55ab4f980f2d576c070000f4/haskell)
1. [Playing with digits](https://www.codewars.com/kata/5552101f47fc5178b1000050/haskell)
1. [Playing with laziness](https://www.codewars.com/kata/5516b80d891547c9b50007fd/haskell)
1. [Playing with passphrases](https://www.codewars.com/kata/559536379512a64472000053/haskell)
1. [Plural](https://www.codewars.com/kata/52ceafd1f235ce81aa00073a/haskell)
1. [Point in Polygon](https://www.codewars.com/kata/530265044b7e23379d00076a/haskell)
1. [Points On A Line](https://www.codewars.com/kata/53b7bc844db8fde50800020a/haskell)
1. [Poker Hands](https://www.codewars.com/kata/5465e8447b8c38c6b20007b9/haskell)
1. [Power of 4](https://www.codewars.com/kata/544d114f84e41094a9000439/haskell)
1. [Power of two](https://www.codewars.com/kata/534d0a229345375d520006a0/haskell)
1. [Powers of 2](https://www.codewars.com/kata/57a083a57cb1f31db7000028/haskell)
1. [Price of Mangoes](https://www.codewars.com/kata/57a77726bb9944d000000b06/haskell)
1. [Prime Factors](https://www.codewars.com/kata/542f3d5fd002f86efc00081a/haskell)
1. [Prime Happy](https://www.codewars.com/kata/59b2ae6b1b5ca3ca240000c1/haskell)
1. [Prime reduction](https://www.codewars.com/kata/59aa6567485a4d03ff0000ca/haskell)
1. [Prime reversion](https://www.codewars.com/kata/59b46276afcda204ed000094/haskell)
1. [Prime Sextuplets](https://www.codewars.com/kata/57bf7fae3b3164dcac000352/haskell)
1. [Primes in numbers](https://www.codewars.com/kata/54d512e62a5e54c96200019e/haskell)
1. [Printer Errors](https://www.codewars.com/kata/56541980fa08ab47a0000040/haskell)
1. [Prize Draw](https://www.codewars.com/kata/5616868c81a0f281e500005c/haskell)
1. [Process trees](https://www.codewars.com/kata/52817f04b70058a1b1000037/haskell)
1. [Product Groups](https://www.codewars.com/kata/5413819730b07c4c6b000067/haskell)
1. [Product of consecutive Fib numbers](https://www.codewars.com/kata/5541f58a944b85ce6d00006a/haskell)
1. [Product of the main diagonal of a square matrix.](https://www.codewars.com/kata/551204b7509063d9ba000b45/haskell)
1. [Proving Trivial Tautologies](https://www.codewars.com/kata/59bdd2ed623654184100000f/haskell)
1. [Pull your words together, man!](https://www.codewars.com/kata/59ad7d2e07157af687000070/haskell)
1. [Pure odd digits primes](https://www.codewars.com/kata/55e0a2af50adf50699000126/haskell)
1. [Pyramid Slide Down](https://www.codewars.com/kata/551f23362ff852e2ab000037/haskell)
1. [Rainfall](https://www.codewars.com/kata/56a32dd6e4f4748cc3000006/haskell)
1. [Raise Me to The Third Power, Search My Divisors... .....Could You Believe that?](https://www.codewars.com/kata/56060ba7b02b967eb1000013/haskell)
1. [Range Extraction](https://www.codewars.com/kata/51ba717bb08c1cd60f00002f/haskell)
1. [Rank Vector](https://www.codewars.com/kata/545f05676b42a0a195000d95/haskell)
1. [Reach Me and Sum my Digits](https://www.codewars.com/kata/55ffb44050558fdb200000a4/haskell)
1. [Recover a secret string from random triplets](https://www.codewars.com/kata/53f40dff5f9d31b813000774/haskell)
1. [Rectangle into Squares](https://www.codewars.com/kata/55466989aeecab5aac00003e/haskell)
1. [Recurrence relations](https://www.codewars.com/kata/550756a881b8bdba99000348/haskell)
1. [Reducing by rules to get the result](https://www.codewars.com/kata/585ba6dff59b3cef3f000132/haskell)
1. [Reducing by steps](https://www.codewars.com/kata/56efab15740d301ab40002ee/haskell)
1. [Regex count lowercase letters](https://www.codewars.com/kata/56a946cd7bd95ccab2000055/haskell)
1. [Regular expression parser](https://www.codewars.com/kata/5470c635304c127cad000f0d/haskell)
1. [Relatively Prime Numbers](https://www.codewars.com/kata/56b0f5f84de0afafce00004e/haskell)
1. [Remove Duplicates](https://www.codewars.com/kata/53e30ec0116393fe1a00060b/haskell)
1. [Remove duplicates from list](https://www.codewars.com/kata/57a5b0dfcf1fa526bb000118/haskell)
1. [Remove exclamation marks](https://www.codewars.com/kata/57a0885cbb9944e24c00008e/haskell)
1. [Remove First and Last Character](https://www.codewars.com/kata/56bc28ad5bdaeb48760009b0/haskell)
1. [Remove String Spaces](https://www.codewars.com/kata/57eae20f5500ad98e50002c5/haskell)
1. [Remove the minimum](https://www.codewars.com/kata/563cf89eb4747c5fb100001b/haskell)
1. [repeatIt](https://www.codewars.com/kata/557af9418895e44de7000053/haskell)
1. [Replace all items](https://www.codewars.com/kata/57ae18c6e298a7a6d5000c7a/haskell)
1. [Replace multiples with string](https://www.codewars.com/kata/546deb27018e9559470000b5/haskell)
1. [Representing complex numbers](https://www.codewars.com/kata/59e5fe367905df7f5c000072/haskell)
1. [Return a sorted list of objects](https://www.codewars.com/kata/52705ed65de62b733f000064/haskell)
1. [Return Negative](https://www.codewars.com/kata/55685cd7ad70877c23000102/haskell)
1. [Return String of First Characters](https://www.codewars.com/kata/5639bdcef2f9b06ce800005b/haskell)
1. [Return substring instance count](https://www.codewars.com/kata/5168b125faced29f66000005/haskell)
1. [Return the Missing Element](https://www.codewars.com/kata/5299413901337c637e000004/haskell)
1. [Returning Strings](https://www.codewars.com/kata/55a70521798b14d4750000a4/haskell)
1. [Reverse list](https://www.codewars.com/kata/57a04da9e298a7ee43000111/haskell)
1. [Reverse List Order](https://www.codewars.com/kata/53da6d8d112bd1a0dc00008b/haskell)
1. [Reverse list recursively](https://www.codewars.com/kata/57a883cfbb9944a97c000088/haskell)
1. [Reverse or rotate?](https://www.codewars.com/kata/56b5afb4ed1f6d5fb0000991/haskell)
1. [Reverse polish notation calculator](https://www.codewars.com/kata/52f78966747862fc9a0009ae/haskell)
1. [Reverse words](https://www.codewars.com/kata/5259b20d6021e9e14c0010d4/haskell)
1. [Reversed sequence ](https://www.codewars.com/kata/5a00e05cc374cb34d100000d/haskell)
1. [Reversed Strings](https://www.codewars.com/kata/5168bb5dfe9a00b126000018/haskell)
1. [Reversed Words](https://www.codewars.com/kata/51c8991dee245d7ddf00000e/haskell)
1. [Reversing Fun](https://www.codewars.com/kata/566efcfbf521a3cfd2000056/haskell)
1. [Rock Paper Scissors!](https://www.codewars.com/kata/5672a98bdbdd995fad00000f/haskell)
1. [Roman Numerals Encoder](https://www.codewars.com/kata/51b62bf6a9c58071c600001b/haskell)
1. [Rot13](https://www.codewars.com/kata/530e15517bc88ac656000716/haskell)
1. [Rotate Array (JS)](https://www.codewars.com/kata/54f8b0c7a58bce9db6000dc4/haskell)
1. [Rotate for a Max](https://www.codewars.com/kata/56a4872cbb65f3a610000026/haskell)
1. [Round to the next multiple of 5.](https://www.codewars.com/kata/55d1d6d5955ec6365400006d/haskell)
1. [Routes in a square grid](https://www.codewars.com/kata/559aa1295f5c38fd7b0000ac/haskell)
1. [Rule 30](https://www.codewars.com/kata/5581e52ac76ffdea700000c1/haskell)
1. [Run-length encoding](https://www.codewars.com/kata/546dba39fa8da224e8000467/haskell)
1. [Russian postal code checker](https://www.codewars.com/kata/552e45cc30b0dbd01100001a/haskell)
1. [SafeSqrt](https://www.codewars.com/kata/57ecdd3d2559761b60000403/haskell)
1. [Salesman's Travel](https://www.codewars.com/kata/56af1a20509ce5b9b000001e/haskell)
1. [Say `Hi` - Person type](https://www.codewars.com/kata/57a852c353ba334961001480/haskell)
1. [Scaling Squared Strings](https://www.codewars.com/kata/56ed20a2c4e5d69155000301/haskell)
1. [Scheduling (Shortest Job First or SJF)](https://www.codewars.com/kata/550cc572b9e7b563be00054f/haskell)
1. [Scoring Tests](https://www.codewars.com/kata/55d2aee99f30dbbf8b000001/haskell)
1. [Scott Encoding](https://www.codewars.com/kata/59c132fb70a3b7efd3000024/haskell)
1. [Scrabble best word](https://www.codewars.com/kata/563f960e3c73813942000015/haskell)
1. [Scrabble Score](https://www.codewars.com/kata/558fa34727c2d274c10000ae/haskell)
1. [Scramblies](https://www.codewars.com/kata/55c04b4cc56a697bb0000048/haskell)
1. [Screen Locking Patterns](https://www.codewars.com/kata/585894545a8a07255e0002f1/haskell)
1. [Second Variation on Caesar Cipher](https://www.codewars.com/kata/55084d3898b323f0aa000546/haskell)
1. [Selective fear of numbers](https://www.codewars.com/kata/55b1fd84a24ad00b32000075/haskell)
1. [Sentence Smash](https://www.codewars.com/kata/53dc23c68a0c93699800041d/haskell)
1. [Sentence to words](https://www.codewars.com/kata/57a05e0172292dd8510001f7/haskell)
1. [Sequence convergence](https://www.codewars.com/kata/59971e64bfccc70748000068/haskell)
1. [Sequences and Series](https://www.codewars.com/kata/5254bd1357d59fbbe90001ec/haskell)
1. [SequenceSum](https://www.codewars.com/kata/5436f26c4e3d6c40e5000282/haskell)
1. [Series of integers from 0 to n](https://www.codewars.com/kata/5841f4fb673ea2a2ae000111/haskell)
1. [SevenAte9](https://www.codewars.com/kata/559f44187fa851efad000087/haskell)
1. [Share prices](https://www.codewars.com/kata/5603a4dd3d96ef798f000068/haskell)
1. [Shop Inventory Manager](https://www.codewars.com/kata/55d1d06def244b18c100007c/haskell)
1. [shorter concat [reverse longer]](https://www.codewars.com/kata/54557d61126a00423b000a45/haskell)
1. [Shortest list, lazily](https://www.codewars.com/kata/585a8bd717cc9027e3000274/haskell)
1. [Shortest Word](https://www.codewars.com/kata/57cebe1dc6fdc20c57000ac9/haskell)
1. [Sierpinski's Gasket](https://www.codewars.com/kata/53ea3ad17b5dfe1946000278/haskell)
1. [Sieve of Eratosthenes](https://www.codewars.com/kata/55f0b69fe3ef582c4100008a/haskell)
1. [SillyCASE](https://www.codewars.com/kata/552ab0a4db0236ff1a00017a/haskell)
1. [Simple  array rotation](https://www.codewars.com/kata/5a16cab2c9fc0e09ce000097/haskell)
1. [Simple  division](https://www.codewars.com/kata/59ec2d112332430ce9000005/haskell)
1. [Simple arithmetic progression](https://www.codewars.com/kata/5a903c0557c562cd7500026f/haskell)
1. [Simple assembler interpreter](https://www.codewars.com/kata/58e24788e24ddee28e000053/haskell)
1. [Simple beads count](https://www.codewars.com/kata/58712dfa5c538b6fc7000569/haskell)
1. [Simple consecutive pairs](https://www.codewars.com/kata/5a3e1319b6486ac96f000049/haskell)
1. [Simple decrypt algo](https://www.codewars.com/kata/58693136b98de0e4910001ab/haskell)
1. [Simple Encryption #1 - Alternating Split](https://www.codewars.com/kata/57814d79a56c88e3e0000786/haskell)
1. [Simple equation reversal](https://www.codewars.com/kata/5aa3af22ba1bb5209f000037/haskell)
1. [Simple fibonacci strings](https://www.codewars.com/kata/5aa39ba75084d7cf45000008/haskell)
1. [Simple frequency sort](https://www.codewars.com/kata/5a8d2bf60025e9163c0000bc/haskell)
1. [Simple Fun #123: DPC Sequence](https://www.codewars.com/kata/58a3b7185973c23795000049/haskell)
1. [Simple Fun #146: Chandos Number](https://www.codewars.com/kata/58aa8368ae929ea2e00000d9/haskell)
1. [Simple Fun #150: Robot Transfer](https://www.codewars.com/kata/58aaa3ca821a767300000017/haskell)
1. [Simple Fun #159: Middle Permutation](https://www.codewars.com/kata/58ad317d1541651a740000c5/haskell)
1. [Simple Fun #194: Binary String](https://www.codewars.com/kata/58c218efd8d3cad11c0000ef/haskell)
1. [Simple Fun #197: Dividing marbles](https://www.codewars.com/kata/58c62573ea6572a69d000006/haskell)
1. [Simple Fun #211: Frog's Jumping](https://www.codewars.com/kata/58fff63f4c5d026cc200000f/haskell)
1. [Simple Fun #239: Permutation Cycle](https://www.codewars.com/kata/5909467de494bbf3d40000d1/haskell)
1. [Simple Fun #261: Whose Move](https://www.codewars.com/kata/59126992f9f87fd31600009b/haskell)
1. [Simple Fun #27: Rectangle Rotation](https://www.codewars.com/kata/5886e082a836a691340000c3/haskell)
1. [Simple Fun #299: Look And Say And Sum](https://www.codewars.com/kata/5922828c80a27c049c000078/haskell)
1. [Simple Fun #329: Best Score](https://www.codewars.com/kata/5951ce09add2b6d9b8000017/haskell)
1. [Simple Fun #343: Add Spaces Between 1 To n](https://www.codewars.com/kata/596c942361c22e6ae2000450/haskell)
1. [Simple Fun #344: Children And Apples](https://www.codewars.com/kata/596f1bdeda9b3b0297000018/haskell)
1. [Simple Fun #354: Lonely Frog III](https://www.codewars.com/kata/59c9e82ea25c8c05860001aa/haskell)
1. [Simple Fun #359: Cut The Number](https://www.codewars.com/kata/59cf17a9a25c8c08f400000b/haskell)
1. [Simple Fun #385: Multitask Windows](https://www.codewars.com/kata/5a24fff71f7f7051bd000097/haskell)
1. [Simple Fun #66: Obtain Max Number](https://www.codewars.com/kata/5893f03c779ce5faab0000f6/haskell)
1. [Simple Interactive Interpreter](https://www.codewars.com/kata/52ffcfa4aff455b3c2000750/haskell)
1. [Simple Maths Test](https://www.codewars.com/kata/5507309481b8bd3b7e001638/haskell)
1. [Simple missing sum](https://www.codewars.com/kata/5a941f3a4a6b34edf900006f/haskell)
1. [Simple multiplication](https://www.codewars.com/kata/583710ccaa6717322c000105/haskell)
1. [Simple nearest prime](https://www.codewars.com/kata/5a9078e24a6b340b340000b8/haskell)
1. [Simple number triangle](https://www.codewars.com/kata/5a906c895084d7ed740000c2/haskell)
1. [Simple palindrome game](https://www.codewars.com/kata/5a26af968882f3523100003d/haskell)
1. [Simple parenthesis removal](https://www.codewars.com/kata/5a3bedd38f27f246c200005f/haskell)
1. [Simple prime streaming](https://www.codewars.com/kata/5a908da30025e995880000e3/haskell)
1. [Simple repeated words](https://www.codewars.com/kata/5a942c461a60f677730032df/haskell)
1. [Simple reversed parenthesis](https://www.codewars.com/kata/5a3f2925b6cfd78fb0000040/haskell)
1. [Simple rotated palindromes](https://www.codewars.com/kata/5a8fbe73373c2e904700008c/haskell)
1. [Simple string characters](https://www.codewars.com/kata/5a29a0898f27f2d9c9000058/haskell)
1. [Simple string indices](https://www.codewars.com/kata/5a24254fe1ce0ec2eb000078/haskell)
1. [Simple string reversal](https://www.codewars.com/kata/5a71939d373c2e634200008e/haskell)
1. [Simple string reversal II](https://www.codewars.com/kata/5a8d1c82373c2e099d0000ac/haskell)
1. [Simple Syntax Tokenizing](https://www.codewars.com/kata/599a0d02755eae7070000079/haskell)
1. [Simplifying multilinear polynomials](https://www.codewars.com/kata/55f89832ac9a66518f000118/haskell)
1. [Simpson's Rule - Approximate Integration](https://www.codewars.com/kata/565abd876ed46506d600000d/haskell)
1. [Single character palindromes](https://www.codewars.com/kata/5a2c22271f7f709eaa0005d3/haskell)
1. [Single character palindromes II](https://www.codewars.com/kata/5a66ea69e6be38219f000110/haskell)
1. [Single Word Pig Latin](https://www.codewars.com/kata/558878ab7591c911a4000007/haskell)
1. [Singletons](https://www.codewars.com/kata/54750ed320c64c64e20002e2/haskell)
1. [Sleigh Authentication](https://www.codewars.com/kata/52adc142b2651f25a8000643/haskell)
1. [Sliding tile puzzle - Worker](https://www.codewars.com/kata/57dc535fd8f9291a0300030d/haskell)
1. [Small enough? - Beginner](https://www.codewars.com/kata/57cc981a58da9e302a000214/haskell)
1. [Snail](https://www.codewars.com/kata/521c2db8ddc89b9b7a0000c1/haskell)
1. [Socialist distribution](https://www.codewars.com/kata/58cfa5bd1c694fe474000146/haskell)
1. [Solving Quadratics](https://www.codewars.com/kata/53d8aea2e584dd9e67000ae6/haskell)
1. [Some Egyptian fractions](https://www.codewars.com/kata/54f8693ea58bce689100065f/haskell)
1. [Sort Arrays (Ignoring Case)](https://www.codewars.com/kata/51f41fe7e8f176e70d0002b9/haskell)
1. [Sort binary tree by levels](https://www.codewars.com/kata/52bef5e3588c56132c0003bc/haskell)
1. [Sort Numbers](https://www.codewars.com/kata/5174a4c0f2769dd8b1000003/haskell)
1. [Sort the Gift Code](https://www.codewars.com/kata/52aeb2f3ad0e952f560005d3/haskell)
1. [Sort the odd](https://www.codewars.com/kata/578aa45ee9fd15ff4600090d/haskell)
1. [Sort two arrays](https://www.codewars.com/kata/5818c52e21a33314e00000cb/haskell)
1. [Sort with a sorting array](https://www.codewars.com/kata/59dc8288fc3c49cc3f000039/haskell)
1. [Sortable Shapes](https://www.codewars.com/kata/586669a8442e3fc307000048/haskell)
1. [Sorted Union](https://www.codewars.com/kata/5729c30961cecadc4f001878/haskell)
1. [Sorted? yes? no? how?](https://www.codewars.com/kata/580a4734d6df748060000045/haskell)
1. [Sorting Dictionaries](https://www.codewars.com/kata/53da6a7e112bd15cbc000012/haskell)
1. [Sorting on planet Twisted-3-7](https://www.codewars.com/kata/58068479c27998b11900056e/haskell)
1. [Special Multiples](https://www.codewars.com/kata/55e785dfcb59864f200000d9/haskell)
1. [Speed Control](https://www.codewars.com/kata/56484848ba95170a8000004d/haskell)
1. [Spies!  Expose the dirty  double crossers](https://www.codewars.com/kata/58b5e8e0c7500953100000f2/haskell)
1. [Split Strings](https://www.codewars.com/kata/515de9ae9dcfc28eb6000001/haskell)
1. [Spy games -  rebuild your decoder](https://www.codewars.com/kata/586988b82e8d9cdc520003ac/haskell)
1. [Sqrt approximation](https://www.codewars.com/kata/52ecde1244751a799b00018a/haskell)
1. [Square Every Digit](https://www.codewars.com/kata/546e2562b03326a88e000020/haskell)
1. [Square into Squares. Protect trees!](https://www.codewars.com/kata/54eb33e5bc1a25440d000891/haskell)
1. [Square Matrix Multiplication](https://www.codewars.com/kata/5263a84ffcadb968b6000513/haskell)
1. [Square(n) Sum](https://www.codewars.com/kata/515e271a311df0350d00000f/haskell)
1. [Squares sequence](https://www.codewars.com/kata/5546180ca783b6d2d5000062/haskell)
1. [Star Triangle](https://www.codewars.com/kata/57a0f354e298a77602000159/haskell)
1. [Statistics for an Athletic Association](https://www.codewars.com/kata/55b3425df71c1201a800009c/haskell)
1. [Steps in k-primes](https://www.codewars.com/kata/5a48948e145c46820b00002f/haskell)
1. [Steps in Primes](https://www.codewars.com/kata/5613d06cee1e7da6d5000055/haskell)
1. [Stone bridge primes](https://www.codewars.com/kata/5a1502db46d84395ab00008a/haskell)
1. [Stop gninnipS My sdroW!](https://www.codewars.com/kata/5264d2b162488dc400000001/haskell)
1. [Strange principal](https://www.codewars.com/kata/55fc061cc4f485a39900001f/haskell)
1. [String  array revisal](https://www.codewars.com/kata/59f08f89a5e129c543000069/haskell)
1. [String array joining in Haskell](https://www.codewars.com/kata/5436bb1df0c10d280900131f/haskell)
1. [String average](https://www.codewars.com/kata/5966847f4025872c7d00015b/haskell)
1. [String doubles](https://www.codewars.com/kata/5a145ab08ba9148dd6000094/haskell)
1. [String Integer Greater-than](https://www.codewars.com/kata/54d3eae3525c153b21000e3b/haskell)
1. [String matchup](https://www.codewars.com/kata/59ca8e8e1a68b7de740001f4/haskell)
1. [String reduction](https://www.codewars.com/kata/59fab1f0c9fc0e7cd4000072/haskell)
1. [String repeat](https://www.codewars.com/kata/57a0e5c372292dd76d000d7e/haskell)
1. [String reverse slicing 101](https://www.codewars.com/kata/586efc2dcf7be0f217000619/haskell)
1. [String Suffixes](https://www.codewars.com/kata/559d34cb2e65e765b90000f0/haskell)
1. [Strings Mix](https://www.codewars.com/kata/5629db57620258aa9d000014/haskell)
1. [Stringy Strings](https://www.codewars.com/kata/563b74ddd19a3ad462000054/haskell)
1. [Sub-array division](https://www.codewars.com/kata/59eb64cba954273cd4000099/haskell)
1. [Substituting Variables Into Strings: Padded Numbers](https://www.codewars.com/kata/51c89385ee245d7ddf000001/haskell)
1. [Sudoku Solver](https://www.codewars.com/kata/5296bc77afba8baa690002d7/haskell)
1. [Sum and Multiply](https://www.codewars.com/kata/59971206e06bbf4407002382/haskell)
1. [Sum Arrays](https://www.codewars.com/kata/53dc54212259ed3d4f00071c/haskell)
1. [Sum by Factors](https://www.codewars.com/kata/54d496788776e49e6b00052f/haskell)
1. [Sum consecutives](https://www.codewars.com/kata/55eeddff3f64c954c2000059/haskell)
1. [Sum it continuously](https://www.codewars.com/kata/59b44d00bf10a439dd00006f/haskell)
1. [Sum of a sequence](https://www.codewars.com/kata/586f6741c66d18c22800010a/haskell)
1. [Sum of all the multiples of 3 or 5](https://www.codewars.com/kata/57f36495c0bb25ecf50000e7/haskell)
1. [Sum of angles](https://www.codewars.com/kata/5a03b3f6a1c9040084001765/haskell)
1. [Sum of array singles](https://www.codewars.com/kata/59f11118a5e129e591000134/haskell)
1. [Sum of differences between products and LCMs](https://www.codewars.com/kata/56e56756404bb1c950000992/haskell)
1. [Sum of Digits / Digital Root](https://www.codewars.com/kata/541c8630095125aba6000c00/haskell)
1. [Sum of integer combinations](https://www.codewars.com/kata/59f3178e3640cef6d90000d5/haskell)
1. [Sum of integers in string](https://www.codewars.com/kata/598f76a44f613e0e0b000026/haskell)
1. [Sum of list of Integer Just's](https://www.codewars.com/kata/57da7ca63150b02e6400026b/haskell)
1. [Sum of list values](https://www.codewars.com/kata/57a0515f53ba33ac5e000245/haskell)
1. [Sum of many ints](https://www.codewars.com/kata/54c2fc0552791928c9000517/haskell)
1. [Sum of Multiples](https://www.codewars.com/kata/57241e0f440cd279b5000829/haskell)
1. [Sum of numbers from 0 to N](https://www.codewars.com/kata/56e9e4f516bcaa8d4f001763/haskell)
1. [Sum of Odd Cubed Numbers](https://www.codewars.com/kata/580dda86c40fa6c45f00028a/haskell)
1. [Sum of odd numbers](https://www.codewars.com/kata/55fd2d567d94ac3bc9000064/haskell)
1. [Sum of positive](https://www.codewars.com/kata/5715eaedb436cf5606000381/haskell)
1. [Sum of prime-indexed elements](https://www.codewars.com/kata/59f38b033640ce9fc700015b/haskell)
1. [Sum of primes](https://www.codewars.com/kata/57679f595dfe8cb026000409/haskell)
1. [Sum of squares less than some number](https://www.codewars.com/kata/57b71a89b69bfc92c7000170/haskell)
1. [Sum of the first nth term of Series](https://www.codewars.com/kata/555eded1ad94b00403000071/haskell)
1. [Sum of Triangular Numbers](https://www.codewars.com/kata/580878d5d27b84b64c000b51/haskell)
1. [Sum Times Tables](https://www.codewars.com/kata/551e51155ed5ab41450006e1/haskell)
1. [Sum up the random string](https://www.codewars.com/kata/55da6c52a94744b379000036/haskell)
1. [Sum Up to Target  Non Adjacents elements](https://www.codewars.com/kata/54554526126a00dbc2000823/haskell)
1. [Sum without highest and lowest number](https://www.codewars.com/kata/576b93db1129fcf2200001e6/haskell)
1. [sum2total](https://www.codewars.com/kata/559fed8454b12433ff0000a2/haskell)
1. [SumFibs](https://www.codewars.com/kata/56662e268c0797cece0000bb/haskell)
1. [Super Coordinate Sums!](https://www.codewars.com/kata/5966ec8e62d030d8530000a7/haskell)
1. [Surrounding Primes for a value](https://www.codewars.com/kata/560b8d7106ede725dd0000e2/haskell)
1. [Swap the head and the tail](https://www.codewars.com/kata/5a34f087c5e28462d9000082/haskell)
1. [Swapping values (Revamped!)](https://www.codewars.com/kata/5956a69343e2a8e67b00000a/haskell)
1. [Symbols counted ](https://www.codewars.com/kata/59ddeeb2fc3c49186f00009c/haskell)
1. [Type Transpiler](https://www.codewars.com/kata/59a6949d398b5d6aec000007/haskell)