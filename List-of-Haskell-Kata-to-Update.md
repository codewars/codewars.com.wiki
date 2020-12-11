The following kata are not compatible with the new GHC 8.8.4. Please help with updating.

1. [(A+B)+C=A+(B+C)? Prove it!](https://www.codewars.com/kata/5c2fcbcba305ad2c4a91122d/haskell)
1. <del>[Ch02 - effective plusNat](https://www.codewars.com/kata/5f874da45e9ce2001988c6bd/haskell)</del>
1. <del>[Fill in the gaps in my timesheet.](https://www.codewars.com/kata/564871e795df155582000013/haskell)</del>
1. <del>[Grouped by commas](https://www.codewars.com/kata/5274e122fc75c0943d000148/haskell)</del>
1. <del>[Hughes' List](https://www.codewars.com/kata/5432d1c4913a65b67d00008d/haskell)</del>
1. [I Liked the SQL Better...](https://www.codewars.com/kata/53d2c97d7152a59b64001033/haskell)
1. [Interpolation Phalanx](https://www.codewars.com/kata/543cb1d8f6b726292d0000d7/haskell) - Johan can't ( yet ) edit. simple `instance Monoid` needs splitting
1. [Metric Units - 1](https://www.codewars.com/kata/5264f5685fda8ed370000265/haskell)
1. <del>[Product Groups](https://www.codewars.com/kata/5413819730b07c4c6b000067/haskell)</del>
1. [Regular expression parser](https://www.codewars.com/kata/5470c635304c127cad000f0d/haskell) - reference solution wants unavailable `Text.ParserCombinators.Poly` - replace?
1. [Simple Interactive Interpreter](https://www.codewars.com/kata/52ffcfa4aff455b3c2000750/haskell)
1. [The most untyped typed language?](https://www.codewars.com/kata/5e924bda0a365a0033b12782/haskell) - error `Simplifier ticks exhausted` ?!?
1. <del>[What's a beet counter to do?](https://www.codewars.com/kata/5bb5880f3cc0597aae00003f/haskell)</del>
1. <del>[What's a beet packer to do?](https://www.codewars.com/kata/5b8898fecc7c036dec00012b/haskell)</del>
1. <del>[Yet another Collatz kata](https://www.codewars.com/kata/5fbfa1f738c33e00082025e0/haskell)</del>

---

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

##### [Multiplying numbers as strings](https://www.codewars.com/kata/55911ef14065454c75000062/haskell)  
Haskell version should be **removed** because this kata is pointless in Haskell (limitation cannot be enforced by virtue).

### List of Kata

The following kata doesn't have GHC 8.2 supported:

*nil*

### List of Kata with `quickCheck`/`quickCheckWith`

*nil*

### List of Kata with `import System.Random`

1. ~~[Befunge Interpreter](https://www.codewars.com/kata/526c7b931666d07889000a3c/haskell)~~ _Required_
1. [Spies!  Expose the dirty  double crossers](https://www.codewars.com/kata/58b5e8e0c7500953100000f2/haskell)