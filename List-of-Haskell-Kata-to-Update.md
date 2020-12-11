The following kata are not compatible with the new GHC 8.8.4. Please help with updating.

1. [(A+B)+C=A+(B+C)? Prove it!](https://www.codewars.com/kata/5c2fcbcba305ad2c4a91122d/haskell)
1. <del>[Breaking into words](https://www.codewars.com/kata/552fd698ac49561baf00006e/haskell)</del>
1. [Ch02 - effective plusNat](https://www.codewars.com/kata/5f874da45e9ce2001988c6bd/haskell)
1. <del>[Daggerlang](https://www.codewars.com/kata/543adc5dc921a46f3e000029/haskell)</del>
1. [Fill in the gaps in my timesheet.](https://www.codewars.com/kata/564871e795df155582000013/haskell)
1. <del>[Find the smallest solution](https://www.codewars.com/kata/5fc2b40107eafd000d3c0b47/haskell)</del>
1. <del>[foldMap all the things!](https://www.codewars.com/kata/543d218022e0f307fb000173/haskell)</del>
1. [Grouped by commas](https://www.codewars.com/kata/5274e122fc75c0943d000148/haskell)
1. [Hughes' List](https://www.codewars.com/kata/5432d1c4913a65b67d00008d/haskell)
1. [I Liked the SQL Better...](https://www.codewars.com/kata/53d2c97d7152a59b64001033/haskell)
1. [Interpolation Phalanx](https://www.codewars.com/kata/543cb1d8f6b726292d0000d7/haskell)
1. <del>[Longest Path in a Grid](https://www.codewars.com/kata/5fc8fd994e1e830009510e92/haskell)</del>
1. [Metric Units - 1](https://www.codewars.com/kata/5264f5685fda8ed370000265/haskell)
1. <del>[Minimum Transactions](https://www.codewars.com/kata/5eb5155b80e7b8002dd10226/haskell)</del>
1. [Product Groups](https://www.codewars.com/kata/5413819730b07c4c6b000067/haskell)
1. [Regular expression parser](https://www.codewars.com/kata/5470c635304c127cad000f0d/haskell)
1. [Simple Interactive Interpreter](https://www.codewars.com/kata/52ffcfa4aff455b3c2000750/haskell)
1. <del>[The King lives! the Elvis operator](https://www.codewars.com/kata/5bdfc4d718bcfdbe3a00010d/haskell)</del>
1. [The most untyped typed language?](https://www.codewars.com/kata/5e924bda0a365a0033b12782/haskell) - error `Simplifier ticks exhausted` ?!?
1. <del>[Two Sum](https://www.codewars.com/kata/52c31f8e6605bcc646000082/haskell)</del>
1. [What's a beet counter to do?](https://www.codewars.com/kata/5bb5880f3cc0597aae00003f/haskell)
1. [What's a beet packer to do?](https://www.codewars.com/kata/5b8898fecc7c036dec00012b/haskell)
1. [Yet another Collatz kata](https://www.codewars.com/kata/5fbfa1f738c33e00082025e0/haskell)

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