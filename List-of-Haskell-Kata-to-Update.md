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

We have the following kata with default version set to GHC 7.10. Any help updating them will be appreciated.

*nil*