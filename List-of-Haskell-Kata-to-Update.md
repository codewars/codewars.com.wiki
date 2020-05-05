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
Haskell version should be **removed** because this kata is pointless in Haskell (limitation cannot be enforced by virtue).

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

The following kata doesn't have GHC 8.2 supported:

1. [Buddy Pairs](https://www.codewars.com/kata/59ccf051dcc4050f7800008f/haskell)

### List of Kata with `quickCheck`/`quickCheckWith`

1. [Allergy to Palindromes.](https://www.codewars.com/kata/5b33452ab6989d2407000100/haskell)
1. [Automorphic Number (Special Numbers Series  #6)](https://www.codewars.com/kata/5a58d889880385c2f40000aa/haskell)
1. [Balanced Number (Special Numbers Series #1 ) ](https://www.codewars.com/kata/5a4e3782880385ba68000018/haskell)
1. [BECOME IMMORTAL](https://www.codewars.com/kata/59568be9cc15b57637000054/haskell)
1. [Bouncing Ball](https://www.codewars.com/kata/5a40c250c5e284a76400008c/haskell)
1. [Challenge Fun #12: Visible Points](https://www.codewars.com/kata/58a6b5f28c08b1e9c40001e7/haskell)
1. [Disarium Number (Special Numbers Series  #3)](https://www.codewars.com/kata/5a53a17bfd56cb9c14000003/haskell)
1. [Duck Shoot - Easy Version](https://www.codewars.com/kata/57d27a0a26427672b900046f/haskell)
1. [Extra Perfect Numbers (Special Numbers Series  #7)](https://www.codewars.com/kata/5a662a02e626c54e87000123/haskell)
1. [Factorial decomposition](https://www.codewars.com/kata/5a045fee46d843effa000070/haskell)
1. [Find Nearest square number](https://www.codewars.com/kata/5a805d8cafa10f8b930005ba/haskell)
1. [Find The Duplicated Number in a Consecutive Unsorted List - Tougher Version](https://www.codewars.com/kata/558f0553803bc3c4720000af/haskell)
1. [Form The Minimum](https://www.codewars.com/kata/5ac6932b2f317b96980000ca/haskell)
1. [Get all array elements except those with specified indexes](https://www.codewars.com/kata/58694d1c2e8d9c6d9b000296/haskell)
1. [Hungarian Vowel Harmony (easy)](https://www.codewars.com/kata/57fd696e26b06857eb0011e7/haskell)
1. [Jumping  Number (Special Numbers Series  #4)](https://www.codewars.com/kata/5a54e796b3bfa8932c0000ed/haskell)
1. [Maximum Gap (Array Series #4)](https://www.codewars.com/kata/5a7893ef0025e9eb50000013/haskell)
1. [Maximum Product ](https://www.codewars.com/kata/5a4138acf28b82aa43000117/haskell)
1. [Maximum Triplet Sum (Array Series #7) ](https://www.codewars.com/kata/5aa1bcda373c2eb596000112/haskell)
1. [Minimum Steps  (Array Series #6)](https://www.codewars.com/kata/5a91a7c5fd8c061367000002/haskell)
1. [Number of Digit d in m-based Number Converted to Base n](https://www.codewars.com/kata/57c18a16c82ce75f4b000020/haskell)
1. [Numerical Palindrome #2 ](https://www.codewars.com/kata/58de819eb76cf778fe00005c/haskell)
1. [Numerical Palindrome #3 ](https://www.codewars.com/kata/58df62fe95923f7a7f0000cc/haskell)
1. [Numerical Palindrome #4](https://www.codewars.com/kata/58df8b4d010a9456140000c7/haskell)
1. [Product  Array (Array Series #5)](https://www.codewars.com/kata/5a905c2157c562994900009d/haskell)
1. [Progressive Spiral Number Position](https://www.codewars.com/kata/5a254114e1ce0ecf6a000168/haskell)
1. [Quick (n choose k) calculator](https://www.codewars.com/kata/55b22ef242ad87345c0000b2/haskell)
1. [Row Weights](https://www.codewars.com/kata/5abd66a5ccfd1130b30000a9/haskell)
1. [Simple Fun #136: Missing Values](https://www.codewars.com/kata/58a66c208b88b2de660000c3/haskell)
1. [Simple Fun #138: Similarity](https://www.codewars.com/kata/58a6841442fd72aeb4000080/haskell)
1. [Simple Fun #144: Distinct Digit Year](https://www.codewars.com/kata/58aa68605aab54a26c0001a6/haskell)
1. [Simple Fun #359: Cut The Number](https://www.codewars.com/kata/59cf17a9a25c8c08f400000b/haskell)
1. [Simple Fun #79: Delete a Digit](https://www.codewars.com/kata/5894318275f2c75695000146/haskell)
1. [Sort by Last Char](https://www.codewars.com/kata/57eba158e8ca2c8aba0002a0/haskell)
1. [Sort Out The Men  From Boys ](https://www.codewars.com/kata/5af15a37de4c7f223e00012d/haskell)
1. [Star Triangle](https://www.codewars.com/kata/57a0f354e298a77602000159/haskell)
1. [Summation Of Primes](https://www.codewars.com/kata/59ab0ca4243eae9fec000088/haskell)
1. [Tidy Number (Special Numbers Series  #9)](https://www.codewars.com/kata/5a87449ab1710171300000fd/haskell)

### List of Kata with `import System.Random`

1. [Array Product (Sans n)](https://www.codewars.com/kata/5b3e609cd58499284100007a/haskell)
1. [Befunge Interpreter](https://www.codewars.com/kata/526c7b931666d07889000a3c/haskell)
1. [Bifid cipher](https://www.codewars.com/kata/5c4a0fe93c3cc13c8b23d802/haskell)
1. [CamelCase Method](https://www.codewars.com/kata/587731fda577b3d1b0001196/haskell)
1. [Cartesian neighbors](https://www.codewars.com/kata/58989a079c70093f3e00008d/haskell)
1. [Church numbers](https://www.codewars.com/kata/546dbd81018e956b51000077/haskell)
1. [Coloured Triangles](https://www.codewars.com/kata/5a25ac6ac5e284cfbe000111/haskell)
1. [Compute a convex hull](https://www.codewars.com/kata/5657d8bdafec0a27c800000f/haskell)
1. [Consecutive k-Primes](https://www.codewars.com/kata/573182c405d14db0da00064e/haskell)
1. [Convexity of a polygon](https://www.codewars.com/kata/59d513169f0cbce39b0000c8/haskell)
1. [Count ones in a segment](https://www.codewars.com/kata/596d34df24a04ee1e3000a25/haskell)
1. [Cut the cake](https://www.codewars.com/kata/586214e1ef065414220000a8/haskell)
1. [DNE equivalent to PEM? Prove It!](https://www.codewars.com/kata/5c36e827348b3e15a56edcbf/haskell)
1. [Element  equals its index](https://www.codewars.com/kata/5b7176768adeae9bc9000056/haskell)
1. [Equational reasoning with scanl](https://www.codewars.com/kata/5de2b8238c47250016ab5dee/haskell)
1. [Esolang Interpreters #2 - Custom Smallfuck Interpreter](https://www.codewars.com/kata/58678d29dbca9a68d80000d7/haskell)
1. [Esolang Interpreters #3 - Custom Paintf**k Interpreter](https://www.codewars.com/kata/5868a68ba44cfc763e00008d/haskell)
1. [Esolang Interpreters #4 - Boolfuck Interpreter](https://www.codewars.com/kata/5861487fdb20cff3ab000030/haskell)
1. [Esolang: InfiniTick](https://www.codewars.com/kata/58817056e7a31c2ceb000052/haskell)
1. [Esolang: MiniBitMove](https://www.codewars.com/kata/587c0138110b20624e000253/haskell)
1. [Esolang: Tick](https://www.codewars.com/kata/587edac2bdf76ea23500011a/haskell)
1. [Esolang: Ticker](https://www.codewars.com/kata/5876e24130b45aaa0c00001d/haskell)
1. [Exclamation marks series #6: Remove n exclamation marks in the sentence from left to right](https://www.codewars.com/kata/57faf7275c991027af000679/haskell)
1. [Fabergè Easter Eggs crush test](https://www.codewars.com/kata/54cb771c9b30e8b5250011d4/haskell)
1. [Faberge easter eggs crush test [linear]](https://www.codewars.com/kata/5976c5a5cd933a7bbd000029/haskell)
1. [False coin](https://www.codewars.com/kata/576461331643f4a8b2001274/haskell)
1. [Fold an array](https://www.codewars.com/kata/57ea70aa5500adfe8a000110/haskell)
1. [Fruit Machine](https://www.codewars.com/kata/590adadea658017d90000039/haskell)
1. [Guess the array](https://www.codewars.com/kata/59392ff00203d9686a0000c6/haskell)
1. [Hanabi: Giving Information](https://www.codewars.com/kata/5dcae2ed8a71fb000f7d2b74/haskell)
1. [Highest Scoring Word](https://www.codewars.com/kata/57eb8fcdf670e99d9b000272/haskell)
1. [How many days are we represented in a foreign country?](https://www.codewars.com/kata/58e93b4706db4d24ee000096/haskell)
1. [How Many Differences of Squares?](https://www.codewars.com/kata/5afa08f23e971553170001e0/haskell)
1. [Image Processing](https://www.codewars.com/kata/5239078120eeabe18f0000da/haskell)
1. [Infinite list of 1's](https://www.codewars.com/kata/57d0695142e44e65e8001346/haskell)
1. [Last digits of N^2 == N](https://www.codewars.com/kata/584dee06fe9c9aef810001e8/haskell)
1. [Lucky Tickets](https://www.codewars.com/kata/5843f66613ee50e56c0000b9/haskell)
1. [Maze Runner](https://www.codewars.com/kata/58663693b359c4a6560001d6/haskell)
1. [Number of Proper Fractions with Denominator d](https://www.codewars.com/kata/55b7bb74a0256d4467000070/haskell)
1. [Point in Polygon](https://www.codewars.com/kata/530265044b7e23379d00076a/haskell)
1. [Range Extraction](https://www.codewars.com/kata/51ba717bb08c1cd60f00002f/haskell)
1. [Recurrence relations](https://www.codewars.com/kata/550756a881b8bdba99000348/haskell)
1. [Scoring Tests](https://www.codewars.com/kata/55d2aee99f30dbbf8b000001/haskell)
1. [Screen Locking Patterns](https://www.codewars.com/kata/585894545a8a07255e0002f1/haskell)
1. [Simple Encryption #1 - Alternating Split](https://www.codewars.com/kata/57814d79a56c88e3e0000786/haskell)
1. [Simple Fun #159: Middle Permutation](https://www.codewars.com/kata/58ad317d1541651a740000c5/haskell)
1. [Simple Fun #211: Frog's Jumping](https://www.codewars.com/kata/58fff63f4c5d026cc200000f/haskell)
1. [Simple Fun #343: Add Spaces Between 1 To n](https://www.codewars.com/kata/596c942361c22e6ae2000450/haskell)
1. [Sorted? yes? no? how?](https://www.codewars.com/kata/580a4734d6df748060000045/haskell)
1. [Spies!  Expose the dirty  double crossers](https://www.codewars.com/kata/58b5e8e0c7500953100000f2/haskell)
1. [Sum it continuously](https://www.codewars.com/kata/59b44d00bf10a439dd00006f/haskell)
1. [Sum of Odd Cubed Numbers](https://www.codewars.com/kata/580dda86c40fa6c45f00028a/haskell)
1. [Symbolic differentiation of prefix expressions](https://www.codewars.com/kata/584daf7215ac503d5a0001ae/haskell)
1. [T.T.T.27: Four piles of apples](https://www.codewars.com/kata/57aae4facf1fa57b3300005d/haskell)
1. [Tarot Score](https://www.codewars.com/kata/5868022b36959fa4a4000527/haskell)
1. [The 5 Love Languages](https://www.codewars.com/kata/5aa7a581fd8c06b552000177/haskell)
1. [The position of a digital string in a infinite digital string](https://www.codewars.com/kata/582c1092306063791c000c00/haskell)
1. [Transform To Prime](https://www.codewars.com/kata/5a946d9fba1bb5135100007c/haskell)
1. [Two cube sums](https://www.codewars.com/kata/55fd4919ce2a1d7c0d0000f3/haskell)
1. [Type Transpiler](https://www.codewars.com/kata/59a6949d398b5d6aec000007/haskell)
1. [Vonhyou's Math Class!](https://www.codewars.com/kata/5a5191208803859da10001a7/haskell)
1. [Word Mesh](https://www.codewars.com/kata/5c1ae703ba76f438530000a2/haskell)