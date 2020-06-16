### Versions

- GHC 7.10.3 ([LTS Haskell 6.24](https://www.stackage.org/lts-6.24))
- GHC 8.2.2 ([LTS Haskell 10.4](https://www.stackage.org/lts-10.4))

### Test Frameworks

#### GHC 7.10.3

Codewars (wraps Hspec)

#### GHC 8.2.2

[Hspec](http://hspec.github.io/)

Note that tests written for 7.10.3 are not compatible with 8.2.2.

```haskell
module ExampleSpec where

import Test.Hspec
import Example

spec :: Spec
spec = do
    describe "add" $ do
        it "adds Nums" $ do
            (add 1 1) `shouldBe` (2 :: Integer)

-- Adding the following line might make this compatible with 7.10
main = hspec spec
```

The test module's name **must end with `Spec`**. `Spec` by itself is not allowed.
Examples: `ExampleSpec`, `Example.ExampleSpec` are allowed while `Spec`, `Example.Spec`, `ExampleTest`, `Example.KataTest` are not.

The common convention is: If the solution's module name is e.g. `YourKata.SomeTask`, **just add `Spec` to the end without a dot**, e.g. `YourKata.SomeTaskSpec`.

### Timeout

12 seconds

### Packages

#### GHC 7.10.3

- esqualeto
- haskell-src-exts
- ifelse
- lens
- parsec
- persistent-sqlite
- persistent-template
- split

#### GHC 8.2.2

- split
- lens
- transformers
- mtl
- text
- vector
- random
- parsec
- megaparsec
  - hspec-megaparsec
- attoparsec
  - hspec-attoparsec
- regex-pcre
- regex-tdfa
- regex-posix
- hspec
- [hspec-codewars](https://github.com/Codewars/hspec-codewars)
- hspec-contrib
- HUnit-approx
- haskell-src-exts

### Services

None

### Language ID

`haskell`
