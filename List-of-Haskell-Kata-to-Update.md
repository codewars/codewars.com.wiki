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

If a kata uses `hidden` from Codewars wrapper, it needs to be rewritten using [`solutionShouldHide`](https://github.com/Codewars/hspec-codewars#solutionshouldhide) from [Test.Hspec.Codewars](https://github.com/Codewars/hspec-codewars). This needs to be imported explicitly in the test file.

### List of Kata

We have the following kata with default version set to GHC 7.10. Any help updating them will be appreciated.

1. [ Calculate Fibonacci  return count of digit occurrences](https://www.codewars.com/kata/5779f894ec8832493f00002d/haskell)
1. [(A+B)+C=A+(B+C)? Prove it!](https://www.codewars.com/kata/5c2fcbcba305ad2c4a91122d/haskell)
1. [4 By 4 Skyscrapers](https://www.codewars.com/kata/5671d975d81d6c1c87000022/haskell)
1. [A Simple Postfix Language](https://www.codewars.com/kata/55a4de202949dca9bd000088/haskell)
1. [A\*B=B\*A? Prove it!](https://www.codewars.com/kata/5c302f562f6fe300155a1933/haskell)
1. [Algebraic Isomorphism](https://www.codewars.com/kata/5917f22dd2563a36a200009c/haskell)
1. [Befunge Interpreter](https://www.codewars.com/kata/526c7b931666d07889000a3c/haskell)
1. [Codewars style ranking system](https://www.codewars.com/kata/51fda2d95d6efda45e00004e/haskell)
1. [Coroutines](https://www.codewars.com/kata/547a77a6b84a1fb8bf000211/haskell)
1. [Correct movie title](https://www.codewars.com/kata/57a34e2b53ba33994d000668/haskell)
1. [Correct the mistakes of the character recognition software](https://www.codewars.com/kata/577bd026df78c19bca0002c0/haskell)
1. [Count by X](https://www.codewars.com/kata/5513795bd3fafb56c200049e/haskell)
1. [Count consonants](https://www.codewars.com/kata/564e7fc20f0b53eb02000106/haskell)
1. [Count Odd Numbers below n](https://www.codewars.com/kata/59342039eb450e39970000a6/haskell)
1. [Count of positives / sum of negatives](https://www.codewars.com/kata/576bb71bbbcf0951d5000044/haskell)
1. [Count ones in a segment](https://www.codewars.com/kata/596d34df24a04ee1e3000a25/haskell)
1. [Count the Digit](https://www.codewars.com/kata/566fc12495810954b1000030/haskell)
1. [Count the Monkeys!](https://www.codewars.com/kata/56f69d9f9400f508fb000ba7/haskell)
1. [Count vowels](https://www.codewars.com/kata/57a1dd9fcf1fa5d0d100005f/haskell)
1. [Counting Change Combinations](https://www.codewars.com/kata/541af676b589989aed0009e7/haskell)
1. [Counting Duplicates](https://www.codewars.com/kata/54bf1c2cd5b56cc47f0007a1/haskell)
1. [Counting power sets](https://www.codewars.com/kata/54381f0b6f032f933c000108/haskell)
1. [Counting sheep...](https://www.codewars.com/kata/54edbc7200b811e956000556/haskell)
1. [Create Phone Number](https://www.codewars.com/kata/525f50e3b73515a6db000b83/haskell)
1. [Credit card issuer checking](https://www.codewars.com/kata/5701e43f86306a615c001868/haskell)
1. [Credit Card Mask](https://www.codewars.com/kata/5412509bd436bd33920011bc/haskell)
1. [Curing Arachnophobia](https://www.codewars.com/kata/5bc73331797b005d18000255/haskell)
1. [Custom sort function](https://www.codewars.com/kata/52105fab0bd0ce9dd00000fe/haskell)
1. [Cycle a list of values](https://www.codewars.com/kata/5456812629ccbf311b000078/haskell)
1. [Daggerlang](https://www.codewars.com/kata/543adc5dc921a46f3e000029/haskell)
1. [Data compression using run-length encoding](https://www.codewars.com/kata/578bf2d8daa01a4ee8000046/haskell)
1. [Data Structure #0 True or False](https://www.codewars.com/kata/5bba2a9940196db222000022/haskell)
1. [Data Types à la Carte](https://www.codewars.com/kata/54808fc8ab03a23e82000a1f/haskell)
1. [Data Types à la Carte [fork]](https://www.codewars.com/kata/592a1c156d6c5a56c800001f/haskell)
1. [Decimal to Factorial and Back](https://www.codewars.com/kata/54e320dcebe1e583250008fd/haskell)
1. [Decipher this! ](https://www.codewars.com/kata/581e014b55f2c52bb00000f8/haskell)
1. [Decode the Morse code ](https://www.codewars.com/kata/54b724efac3d5402db00065e/haskell)
1. [Decode the Morse code, advanced](https://www.codewars.com/kata/54b72c16cd7f5154e9000457/haskell)
1. [Decode the Morse code, for real](https://www.codewars.com/kata/54acd76f7207c6a2880012bb/haskell)
1. [Decompose a number](https://www.codewars.com/kata/55ec80d40d5de30631000025/haskell)
1. [Delete occurrences of an element if it occurs more than n times](https://www.codewars.com/kata/554ca54ffa7d91b236000023/haskell)
1. [Deodorant Evaporator](https://www.codewars.com/kata/5506b230a11c0aeab3000c1f/haskell)
1. [Descending Order](https://www.codewars.com/kata/5467e4d82edf8bbf40000155/haskell)
1. [Describe a list ](https://www.codewars.com/kata/57a4a3e653ba3346bc000810/haskell)
1. [Detect Pangram](https://www.codewars.com/kata/545cedaa9943f7fe7b000048/haskell)
1. [Determining if a graph has a solution](https://www.codewars.com/kata/53223653a191940f2b000877/haskell)
1. [Dice rolls threshold](https://www.codewars.com/kata/55d18ceefdc5aba4290000e5/haskell)
1. [Dictionary sequence](https://www.codewars.com/kata/55c24ce1fb411bbdd1000009/haskell)
1. [Difference Of Squares](https://www.codewars.com/kata/558f9f51e85b46e9fa000025/haskell)
1. [Digitize](https://www.codewars.com/kata/5417423f9e2e6c2f040002ae/haskell)
1. [Digits explosion](https://www.codewars.com/kata/585b1fafe08bae9988000314/haskell)
1. [Diophantine Equation](https://www.codewars.com/kata/554f76dca89983cc400000bb/haskell)
1. [Directions Reduction](https://www.codewars.com/kata/550f22f4d758534c1100025a/haskell)
1. [Disease Spread](https://www.codewars.com/kata/566543703c72200f0b0000c9/haskell)
1. [Disemvowel Trolls](https://www.codewars.com/kata/52fba66badcd10859f00097e/haskell)
1. [Disgruntled Employee](https://www.codewars.com/kata/541103f0a0e736c8e40011d5/haskell)
1. [Disguised sequences (II)](https://www.codewars.com/kata/56fe17fcc25bf3e19a000292/haskell)
1. [Distance from the average](https://www.codewars.com/kata/568ff914fc7a40a18500005c/haskell)
1. [Divisible Ints](https://www.codewars.com/kata/566859a83557837d9700001a/haskell)
1. [DNA GC-content](https://www.codewars.com/kata/5747a9bbe2fab9a0c400012f/haskell)
1. [DNA to RNA Conversion](https://www.codewars.com/kata/5556282156230d0e5e000089/haskell)
1. [DNE equivalent to PEM? Prove It!](https://www.codewars.com/kata/5c36e827348b3e15a56edcbf/haskell)
1. [Do you speak retsec?](https://www.codewars.com/kata/5516ab668915478845000780/haskell)
1. [Does my number look big in this?](https://www.codewars.com/kata/5287e858c6b5a9678200083c/haskell)
1. [Dominant array elements](https://www.codewars.com/kata/5a04133e32b8b998dc000089/haskell)
1. [Don't give me five!](https://www.codewars.com/kata/5813d19765d81c592200001a/haskell)
1. [Double Char](https://www.codewars.com/kata/56b1f01c247c01db92000076/haskell)
1. [Double Every Other](https://www.codewars.com/kata/5809c661f15835266900010a/haskell)
1. [Dragon's Curve](https://www.codewars.com/kata/53ad7224454985e4e8000eaa/haskell)
1. [Draw a Circle.](https://www.codewars.com/kata/59c804d923dacc6c41000004/haskell)
1. [Dropcaps](https://www.codewars.com/kata/559e5b717dd758a3eb00005a/haskell)
1. [Drying Potatoes](https://www.codewars.com/kata/58ce8725c835848ad6000007/haskell)
1. [Dubstep](https://www.codewars.com/kata/551dc350bf4e526099000ae5/haskell)
1. [Ease the StockBroker](https://www.codewars.com/kata/54de3257f565801d96001200/haskell)
1. [Easy Cyclist's Training](https://www.codewars.com/kata/5879f95892074d769f000272/haskell)
1. [Easy Diagonal](https://www.codewars.com/kata/559b8e46fa060b2c6a0000bf/haskell)
1. [Easy Line](https://www.codewars.com/kata/56e7d40129035aed6c000632/haskell)
1. [Easy wallpaper](https://www.codewars.com/kata/567501aec64b81e252000003/haskell)
1. [Emirps](https://www.codewars.com/kata/55de8eabd9bef5205e0000ba/haskell)
1. [Encrypt this!](https://www.codewars.com/kata/5848565e273af816fb000449/haskell)
1. [Equal Sides Of An Array](https://www.codewars.com/kata/5679aa472b8f57fb8c000047/haskell)
1. [Equation Discovery](https://www.codewars.com/kata/59dfa63727ee00ac4700023d/haskell)
1. [Escape the Mines !](https://www.codewars.com/kata/5326ef17b7320ee2e00001df/haskell)
1. [Escape the Mines or die !](https://www.codewars.com/kata/5933d213cff4acb19300006c/haskell)
1. [Esolang Interpreters #1 - Introduction to Esolangs and My First Interpreter (MiniStringFuck)](https://www.codewars.com/kata/586dd26a69b6fd46dd0000c0/haskell)
1. [Esolang Interpreters #2 - Custom Smallfuck Interpreter](https://www.codewars.com/kata/58678d29dbca9a68d80000d7/haskell)
1. [Esolang Interpreters #3 - Custom Paintf**k Interpreter](https://www.codewars.com/kata/5868a68ba44cfc763e00008d/haskell)
1. [Esolang: InfiniTick](https://www.codewars.com/kata/58817056e7a31c2ceb000052/haskell)
1. [Esolang: MiniBitMove](https://www.codewars.com/kata/587c0138110b20624e000253/haskell)
1. [Esolang: Tick](https://www.codewars.com/kata/587edac2bdf76ea23500011a/haskell)
1. [Esolang: Ticker](https://www.codewars.com/kata/5876e24130b45aaa0c00001d/haskell)
1. [esreveR](https://www.codewars.com/kata/5413759479ba273f8100003d/haskell)
1. [Estimating Amounts of Subsets](https://www.codewars.com/kata/584703d76f6cf6ffc6000275/haskell)
1. [Euler's method for a first-order ODE](https://www.codewars.com/kata/56347fcfd086de8f11000014/haskell)
1. [Even numbers in an array](https://www.codewars.com/kata/5a431c0de1ce0ec33a00000c/haskell)
1. [Even or Odd](https://www.codewars.com/kata/53da3dbb4a5168369a0000fe/haskell)
1. [Excel sheet column numbers](https://www.codewars.com/kata/55ee3ebff71e82a30000006a/haskell)
1. [Excessively Abundant Numbers](https://www.codewars.com/kata/56a75b91688b49ad94000015/haskell)
1. [Exclamation marks series #1: Remove a exclamation mark from the end of string](https://www.codewars.com/kata/57fae964d80daa229d000126/haskell)
1. [Exclamation marks series #11: Replace all vowel to exclamation mark in the sentence](https://www.codewars.com/kata/57fb09ef2b5314a8a90001ed/haskell)
1. [Exclamation marks series #13: Count the number of exclamation marks and question marks, return the product](https://www.codewars.com/kata/57fb142297e0860073000064/haskell)
1. [Exclamation marks series #17: Put the exclamation marks and question marks to the balance, Are they balanced?](https://www.codewars.com/kata/57fb44a12b53146fe1000136/haskell)
1. [Exclamation marks series #2: Remove all exclamation marks from the end of sentence](https://www.codewars.com/kata/57faece99610ced690000165/haskell)
1. [Exclamation marks series #3: Remove all exclamation marks from sentence except at the end](https://www.codewars.com/kata/57faefc42b531482d5000123/haskell)
1. [Exclamation marks series #4: Remove all exclamation marks from sentence but ensure a exclamation mark at the end of string](https://www.codewars.com/kata/57faf12b21c84b5ba30001b0/haskell)
1. [Exclamation marks series #5: Remove all exclamation marks from the end of words](https://www.codewars.com/kata/57faf32df815ebd49e000117/haskell)
1. [Exclamation marks series #6: Remove n exclamation marks in the sentence from left to right](https://www.codewars.com/kata/57faf7275c991027af000679/haskell)
1. [Exclamation marks series #8: Move all exclamation marks to the end of the sentence](https://www.codewars.com/kata/57fafd0ed80daac48800019f/haskell)
1. [Exclusive "or" (xor) Logical Operator](https://www.codewars.com/kata/56fa3c5ce4d45d2a52001b3c/haskell)
1. [Exercise in Summing](https://www.codewars.com/kata/52cd0d600707d0abcd0003eb/haskell)
1. [Exes and Ohs](https://www.codewars.com/kata/55908aad6620c066bc00002a/haskell)
1. [Exponentials as fractions](https://www.codewars.com/kata/54f5f22a00ecc4184c000034/haskell)
1. [Expression Transpiler](https://www.codewars.com/kata/597ccf7613d879c4cb00000f/haskell)
1. [Fabergè Easter Eggs crush test](https://www.codewars.com/kata/54cb771c9b30e8b5250011d4/haskell)
1. [Faberge easter eggs crush test [linear]](https://www.codewars.com/kata/5976c5a5cd933a7bbd000029/haskell)
1. [Factorial](https://www.codewars.com/kata/57a049e253ba33ac5e000212/haskell)
1. [Factorial decomposition](https://www.codewars.com/kata/5a045fee46d843effa000070/haskell)
1. [Factorial tail](https://www.codewars.com/kata/55c4eb777e07c13528000021/haskell)
1. [Failed Filter - Bug Fixing #3](https://www.codewars.com/kata/55c606e6babfc5b2c500007c/haskell)
1. [Fake Binary](https://www.codewars.com/kata/57eae65a4321032ce000002d/haskell)
1. [False coin](https://www.codewars.com/kata/576461331643f4a8b2001274/haskell)
1. [Feynman's square question](https://www.codewars.com/kata/551186edce486caa61000f5c/haskell)
1. [Fibo akin](https://www.codewars.com/kata/5772382d509c65de7e000982/haskell)
1. [Fibonacci](https://www.codewars.com/kata/57a1d5ef7cb1f3db590002af/haskell)
1. [Fibonacci Rabbits](https://www.codewars.com/kata/5559e4e4bbb3925164000125/haskell)
1. [Fibonacci, Tribonacci and friends](https://www.codewars.com/kata/556e0fccc392c527f20000c5/haskell)
1. [Figurate Numbers #1 - Pentagonal Number](https://www.codewars.com/kata/55ab9eee6badbdaf72000075/haskell)
1. [Figurate Numbers #2 - Pronic Number](https://www.codewars.com/kata/55b1e5c4cbe09e46b3000034/haskell)
1. [Fill in the gaps in my timesheet.](https://www.codewars.com/kata/564871e795df155582000013/haskell)
1. [Filter Coffee](https://www.codewars.com/kata/56069d0c4af7f633910000d3/haskell)
1. [Filter the number](https://www.codewars.com/kata/55b051fac50a3292a9000025/haskell)
1. [Finally tagless interpreter](https://www.codewars.com/kata/5424e3bc430ca2e577000048/haskell)
1. [Financing Plan on Planet XY140Z-n](https://www.codewars.com/kata/559ce00b70041bc7b600013d/haskell)
1. [Find all possible number combos that sum to a number](https://www.codewars.com/kata/555b1890a75b930e63000023/haskell)
1. [Find Count of Most Frequent Item in an Array](https://www.codewars.com/kata/56582133c932d8239900002e/haskell)
1. [Find divisors of a number](https://www.codewars.com/kata/542c0f198e077084c0000c2e/haskell)
1. [Find Fibonacci last digit](https://www.codewars.com/kata/56b7251b81290caf76000978/haskell)
1. [Find last Fibonacci digit [hardcore version]](https://www.codewars.com/kata/56b7771481290cc283000f28/haskell)
1. [Find max recursively](https://www.codewars.com/kata/57a8873cbb99449e300000ba/haskell)
1. [Find min and max](https://www.codewars.com/kata/57a1ae8c7cb1f31e4e000130/haskell)
1. [Find Numbers with Same Amount of Divisors](https://www.codewars.com/kata/55f1614853ddee8bd4000014/haskell)
1. [Find the capitals](https://www.codewars.com/kata/539ee3b6757843632d00026b/haskell)
1. [Find the discounted prices](https://www.codewars.com/kata/56f3ed90de254a2ca7000e20/haskell)
1. [Find the divisors! ](https://www.codewars.com/kata/544aed4c4a30184e960010f4/haskell)
1. [Find the First Number in Having a Certain Number of Divisors I](https://www.codewars.com/kata/5612ab201830eb000f0000c0/haskell)
1. [Find the GCF of Two Numbers](https://www.codewars.com/kata/579e3476cf1fa55592000045/haskell)
1. [Find the k-th Element of a list safely](https://www.codewars.com/kata/54411212cf36259c04000f04/haskell)
1. [Find the K'th Element of a List](https://www.codewars.com/kata/5416356b1b28a5e297000bc7/haskell)
1. [Find the lucky numbers](https://www.codewars.com/kata/580435ab150cca22650001fb/haskell)
1. [Find the middle element](https://www.codewars.com/kata/545a4c5a61aa4c6916000755/haskell)
1. [Find the Mine!](https://www.codewars.com/kata/528d9adf0e03778b9e00067e/haskell)
1. [Find the missing letter](https://www.codewars.com/kata/5839edaa6754d6fec10000a2/haskell)
1. [Find the missing term in an Arithmetic Progression](https://www.codewars.com/kata/52de553ebb55d1fca3000371/haskell)
1. [Find the odd int](https://www.codewars.com/kata/54da5a58ea159efa38000836/haskell)
1. [Find The Parity Outlier](https://www.codewars.com/kata/5526fc09a1bbd946250002dc/haskell)
1. [Find the smallest](https://www.codewars.com/kata/573992c724fc289553000e95/haskell)
1. [Find the smallest  power higher than a given a value](https://www.codewars.com/kata/56ba65c6a15703ac7e002075/haskell)
1. [Find the smallest integer in the array](https://www.codewars.com/kata/55a2d7ebe362935a210000b2/haskell)
1. [Find the unique number](https://www.codewars.com/kata/585d7d5adb20cf33cb000235/haskell)
1. [Find the unique number](https://www.codewars.com/kata/55f81f9aa51f9b72a200002f/haskell)
1. [Find the vowels](https://www.codewars.com/kata/5680781b6b7c2be860000036/haskell)
1. [Finding an appointment](https://www.codewars.com/kata/525f277c7103571f47000147/haskell)
1. [Finding the Closest Maximum Values of a Function to an Upper Limit](https://www.codewars.com/kata/56085481f82c1672d000001f/haskell)
1. [first character that repeats](https://www.codewars.com/kata/54f9f4d7c41722304e000bbb/haskell)
1. [First Variation on Caesar Cipher](https://www.codewars.com/kata/5508249a98b3234f420000fb/haskell)
1. [First-Class Function Factory](https://www.codewars.com/kata/563f879ecbb8fcab31000041/haskell)
1. [Five Fundamental Monads](https://www.codewars.com/kata/547202bdf7587835d9000c46/haskell)
1. [Fix it](https://www.codewars.com/kata/5443dd2d7fc4478154000ac6/haskell)
1. [Fixed length palindromes](https://www.codewars.com/kata/59f0ee47a5e12962cb0000bf/haskell)
1. [Fixed xor](https://www.codewars.com/kata/580f1220df91273ee90001e7/haskell)
1. [Fixed-length integer partitions](https://www.codewars.com/kata/553291f451ab4fbcdc0001c6/haskell)
1. [Fizz / Buzz](https://www.codewars.com/kata/51dda84f91f5b5608b0004cc/haskell)
1. [Fizz Buzz](https://www.codewars.com/kata/5300901726d12b80e8000498/haskell)
1. [Fizz Buzz Cuckoo Clock](https://www.codewars.com/kata/58485a43d750d23bad0000e6/haskell)
1. [Flatten a tree](https://www.codewars.com/kata/56a4270061589f48aa000012/haskell)
1. [Flattening Lists](https://www.codewars.com/kata/54474afb46324f45190000a5/haskell)
1. [Floating-point Approximation (I)](https://www.codewars.com/kata/58184387d14fc32f2b0012b2/haskell)
1. [Floating-point Approximation (II)](https://www.codewars.com/kata/581ee0db1bbdd04e010002fd/haskell)
1. [Fold an array](https://www.codewars.com/kata/57ea70aa5500adfe8a000110/haskell)
1. [Folding through a fixed point](https://www.codewars.com/kata/54289bfc929cdbbbfd000213/haskell)
1. [Folding your way to the moon](https://www.codewars.com/kata/58f0ba42e89aa6158400000e/haskell)
1. [foldMap all the things!](https://www.codewars.com/kata/543d218022e0f307fb000173/haskell)
1. [Format Text](https://www.codewars.com/kata/559c7b6e3c38b1d1b900006f/haskell)
1. [Format words into a sentence](https://www.codewars.com/kata/51689e27fe9a00b126000004/haskell)
1. [Formatting decimal places #0](https://www.codewars.com/kata/5641a03210e973055a00000d/haskell)
1. [Formatting decimal places #1](https://www.codewars.com/kata/5641c3f809bf31f008000042/haskell)
1. [Fractions class](https://www.codewars.com/kata/572bbd7c72a38bd878000a73/haskell)
1. [Frequency Frenzy 2: Endure equal elements](https://www.codewars.com/kata/544a2d3818b8e00084000336/haskell)
1. [Frequency sequence](https://www.codewars.com/kata/585a033e3a36cdc50a00011c/haskell)
1. [Friends](https://www.codewars.com/kata/5ad29cd95e8240dd85000b54/haskell)
1. [From-To-Step Sequence Generator](https://www.codewars.com/kata/56459c0df289d97bd7000083/haskell)
1. [Fruit Machine](https://www.codewars.com/kata/590adadea658017d90000039/haskell)
1. [Function 1 - hello world](https://www.codewars.com/kata/523b4ff7adca849afe000035/haskell)
1. [Functional Addition](https://www.codewars.com/kata/538835ae443aae6e03000547/haskell)
1. [Functional streams](https://www.codewars.com/kata/5512ec4bbe2074421d00028c/haskell)
1. [Functions of Integers on Cartesian Plane](https://www.codewars.com/kata/559e3224324a2b6e66000046/haskell)
1. [Gap in Primes](https://www.codewars.com/kata/561e9c843a2ef5a40c0000a4/haskell)
1. [Gaussian arithmetic](https://www.codewars.com/kata/55182e34a5808b90f4001335/haskell)
1. [Gaussian primes](https://www.codewars.com/kata/54d6abf84a35017d30000b26/haskell)
1. [Generalizing the N-Queens problem](https://www.codewars.com/kata/587401831c6060881c0004fa/haskell)
1. [Generic numeric template formatter](https://www.codewars.com/kata/59901fb5917839fe41000029/haskell)
1. [Geometry Basics: Distance between points in 3D](https://www.codewars.com/kata/58dceee2c9613aacb40000b9/haskell)
1. [Get all possible products of two lists of numbers](https://www.codewars.com/kata/57da6a507691c30926000042/haskell)
1. [Get initials from person name](https://www.codewars.com/kata/57b56af6b69bfcffb80000d7/haskell)
1. [Get length of the list recursively](https://www.codewars.com/kata/57a83e447cb1f32de80000d5/haskell)
1. [Get list sum recursively](https://www.codewars.com/kata/57a84137cf1fa5f9f80000d6/haskell)
1. [Get n first prime numbers](https://www.codewars.com/kata/57a1a89fcf1fa56b8600154a/haskell)
1. [Get number from string](https://www.codewars.com/kata/57a37f3cbb99449513000cd8/haskell)
1. [Get Smallest Common Factor](https://www.codewars.com/kata/5933af2db328fbc731000010/haskell)
1. [Get the Excel column title!](https://www.codewars.com/kata/56d082c24f60457198000e77/haskell)
1. [Get the mean of an array](https://www.codewars.com/kata/563e320cee5dddcf77000158/haskell)
1. [Get the Middle Character](https://www.codewars.com/kata/56747fd5cb988479af000028/haskell)
1. [GET TO THE CHOPPA!](https://www.codewars.com/kata/5573f28798d3a46a4900007a/haskell)
1. [Getting along with Integer Partitions](https://www.codewars.com/kata/55cf3b567fc0e02b0b00000b/haskell)
1. [Go so far around to the right that you end up left](https://www.codewars.com/kata/5424e78460d77749f2000279/haskell)
1. [Going to the cinema](https://www.codewars.com/kata/562f91ff6a8b77dfe900006e/haskell)
1. [Going to zero or to infinity?](https://www.codewars.com/kata/55a29405bc7d2efaff00007c/haskell)
1. [Grader](https://www.codewars.com/kata/53d16bd82578b1fb5b00128c/haskell)
1. [Gradually Adding Parameters](https://www.codewars.com/kata/555b73a81a6285b6ce000047/haskell)
1. [Grasshopper - Combine strings](https://www.codewars.com/kata/55f73f66d160f1f1db000059/haskell)
1. [Grasshopper - Summation](https://www.codewars.com/kata/55d24f55d7dd296eb9000030/haskell)
1. [Greatest common divisor](https://www.codewars.com/kata/5500d54c2ebe0a8e8a0003fd/haskell)
1. [Greet Me](https://www.codewars.com/kata/535474308bb336c9980006f2/haskell)
1. [Group in 10s](https://www.codewars.com/kata/5694d22eb15d78fe8d00003a/haskell)
1. [Grouped by commas](https://www.codewars.com/kata/5274e122fc75c0943d000148/haskell)
1. [Growth of a Population](https://www.codewars.com/kata/563b662a59afc2b5120000c6/haskell)
1. [Guess the array](https://www.codewars.com/kata/59392ff00203d9686a0000c6/haskell)
1. [Hamming Distance](https://www.codewars.com/kata/5410c0e6a0e736cf5b000e69/haskell)
1. [Hamming Distance - Part 1: Binary codes](https://www.codewars.com/kata/5624e574ec6034c3a20000e6/haskell)
1. [Hamming Numbers](https://www.codewars.com/kata/526d84b98f428f14a60008da/haskell)
1. [Hanoi record](https://www.codewars.com/kata/534eb5ad704a49dcfa000ba6/haskell)
1. [Happy numbers](https://www.codewars.com/kata/5464cbfb1e0c08e9b3000b3e/haskell)
1. [Harshad or Niven numbers](https://www.codewars.com/kata/54a0689443ab7271a90000c6/haskell)
1. [Head, Tail, Init and Last](https://www.codewars.com/kata/54592a5052756d5c5d0009c3/haskell)
1. [Heads and Legs](https://www.codewars.com/kata/574c5075d27783851800169e/haskell)
1. [Heathrow to London](https://www.codewars.com/kata/57fd829e98f76d18fa0004e9/haskell)
1. [Help Bob count letters and digits.](https://www.codewars.com/kata/5738f5ea9545204cec000155/haskell)
1. [Help Kiyo きよ solve her problems LCM Fun!](https://www.codewars.com/kata/5872bb7faa04282110000124/haskell)
1. [Help Suzuki rake his garden!](https://www.codewars.com/kata/571c1e847beb0a8f8900153d/haskell)
1. [Help the bookseller !](https://www.codewars.com/kata/54dc6f5a224c26032800005c/haskell)
1. [Help the Fruit Guy](https://www.codewars.com/kata/557af4c6169ac832300000ba/haskell)
1. [Help your granny!](https://www.codewars.com/kata/5536a85b6ed4ee5a78000035/haskell)
1. [Hero's root](https://www.codewars.com/kata/55efecb8680f47654c000095/haskell)
1. [Heron's formula](https://www.codewars.com/kata/57aa218e72292d98d500240f/haskell)
1. [Hex to Decimal](https://www.codewars.com/kata/57a4d500e298a7952100035d/haskell)
1. [Hidden "Cubic" numbers](https://www.codewars.com/kata/55031bba8cba40ada90011c4/haskell)
1. [Highest and Lowest](https://www.codewars.com/kata/554b4ac871d6813a03000035/haskell)
1. [Highest number with two prime factors](https://www.codewars.com/kata/55f347cfb44b879e1e00000d/haskell)
1. [Highest Rank Number in an Array](https://www.codewars.com/kata/5420fc9bb5b2c7fd57000004/haskell)
1. [Highest Scoring Word](https://www.codewars.com/kata/57eb8fcdf670e99d9b000272/haskell)
1. [Holiday I - Temperature in Bali](https://www.codewars.com/kata/57e8e9df2aee49c0280009ab/haskell)
1. [Holiday V - SeaSick Snorkelling](https://www.codewars.com/kata/57e90bcc97a0592126000064/haskell)
1. [House of cards](https://www.codewars.com/kata/543abbc35f0461d28f000c11/haskell)
1. [How Green Is My Valley?](https://www.codewars.com/kata/56e3cd1d93c3d940e50006a4/haskell)
1. [How low do you go?](https://www.codewars.com/kata/583872e3c233416868000162/haskell)
1. [How many are smaller than me?](https://www.codewars.com/kata/56a1c074f87bc2201200002e/haskell)
1. [How many days are we represented in a foreign country?](https://www.codewars.com/kata/58e93b4706db4d24ee000096/haskell)
1. [How Many Differences of Squares?](https://www.codewars.com/kata/5afa08f23e971553170001e0/haskell)
1. [How many dots are covered](https://www.codewars.com/kata/590c6a479f4b9f28e6000084/haskell)
1. [How many lightsabers do you own?](https://www.codewars.com/kata/51f9d93b4095e0a7200001b8/haskell)
1. [How Many Numbers?](https://www.codewars.com/kata/55d8aa568dec9fb9e200004a/haskell)
1. [How Many Numbers? II](https://www.codewars.com/kata/55f5efd21ad2b48895000040/haskell)
1. [How many times does it contain?](https://www.codewars.com/kata/584466950d3bedb9b300001f/haskell)
1. [How many twos?](https://www.codewars.com/kata/56aed5db9d5cb55de000001c/haskell)
1. [How Much?](https://www.codewars.com/kata/55b4d87a3766d9873a0000d4/haskell)
1. [HTML Complementary Color](https://www.codewars.com/kata/56be4affc5dc03b84b001d2d/haskell)
1. [Huffman Encoding](https://www.codewars.com/kata/54cf7f926b85dcc4e2000d9d/haskell)
1. [Hughes' List](https://www.codewars.com/kata/5432d1c4913a65b67d00008d/haskell)
1. [Human readable duration format](https://www.codewars.com/kata/52742f58faf5485cae000b9a/haskell)
1. [Human Readable Time](https://www.codewars.com/kata/52685f7382004e774f0001f7/haskell)
1. [Hungarian Vowel Harmony (easy)](https://www.codewars.com/kata/57fd696e26b06857eb0011e7/haskell)
1. [Hungarian Vowel Harmony (harder)](https://www.codewars.com/kata/57fe5b7108d102fede00137a/haskell)
1. [Hungry Sequence](https://www.codewars.com/kata/59842c635dacec84e500001d/haskell)
1. [Hutton's Razor](https://www.codewars.com/kata/543833d86f032f0942000264/haskell)
1. [Hyper Sphere](https://www.codewars.com/kata/52de9bd621c71b919c000592/haskell)
1. [I Liked the SQL Better...](https://www.codewars.com/kata/53d2c97d7152a59b64001033/haskell)
1. [I love Lisp](https://www.codewars.com/kata/598a82f07bad362e1d000003/haskell)
1. [I love you,  a little ,  a lot,  passionately ... not at all](https://www.codewars.com/kata/57f24e6a18e9fad8eb000296/haskell)
1. [Image Processing](https://www.codewars.com/kata/5239078120eeabe18f0000da/haskell)
1. [Implementing complex numbers](https://www.codewars.com/kata/59e74fb5fc3c49f1e2000028/haskell)
1. [Indexed capitalization](https://www.codewars.com/kata/59cfc09a86a6fdf6df0000f1/haskell)
1. [Infinite list of 1's](https://www.codewars.com/kata/57d0695142e44e65e8001346/haskell)
1. [int32 to IPv4](https://www.codewars.com/kata/52e88b39ffb6ac53a400022e/haskell)
1. [Integer depth](https://www.codewars.com/kata/59b401e24f98a813f9000026/haskell)
1. [Integer reduction](https://www.codewars.com/kata/59fd6d2332b8b9955200005f/haskell)
1. [Integer triangles](https://www.codewars.com/kata/55db7b239a11ac71d600009d/haskell)
1. [Integers: Recreation One](https://www.codewars.com/kata/55aa075506463dac6600010d/haskell)
1. [Integers: Recreation Two](https://www.codewars.com/kata/55e86e212fce2aae75000060/haskell)
1. [Interpolation Phalanx](https://www.codewars.com/kata/543cb1d8f6b726292d0000d7/haskell)
1. [Invert values](https://www.codewars.com/kata/5899dc03bc95b1bf1b0000ad/haskell)
1. [Invisible cubes](https://www.codewars.com/kata/560d6ebe7a8c737c52000084/haskell)
1. [Irreducible Sum of Rationals](https://www.codewars.com/kata/5517fcb0236c8826940003c9/haskell)
1. [Is  my friend cheating?](https://www.codewars.com/kata/5547cc7dcad755e480000004/haskell)
1. [Is a number prime?](https://www.codewars.com/kata/5262119038c0985a5b00029f/haskell)
1. [Is it a digit?](https://www.codewars.com/kata/57a06c1b7cb1f3e15b00082b/haskell)
1. [Is it a letter?](https://www.codewars.com/kata/57a06b07cf1fa58b2b000252/haskell)
1. [Is it a palindrome?](https://www.codewars.com/kata/57a1fd2ce298a731b20006a4/haskell)
1. [Is it a vowel on this position?](https://www.codewars.com/kata/5a2b7edcb6486a856e00005b/haskell)
1. [Is it whitespace?](https://www.codewars.com/kata/57a06e21e298a7b5ae000229/haskell)
1. [Is n divisible by (...)?](https://www.codewars.com/kata/558ee8415872565824000007/haskell)
1. [Is the string uppercase?](https://www.codewars.com/kata/56cd44e1aa4ac7879200010b/haskell)
1. [Is this a triangle?](https://www.codewars.com/kata/56606694ec01347ce800001b/haskell)
1. [Is this my tail?](https://www.codewars.com/kata/56f695399400f5d9ef000af5/haskell)
1. [ISBN-10 Validation](https://www.codewars.com/kata/51fc12de24a9d8cb0e000001/haskell)
1. [Isograms](https://www.codewars.com/kata/54ba84be607a92aa900000f1/haskell)
1. [Jaden Casing Strings](https://www.codewars.com/kata/5390bac347d09b7da40006f6/haskell)
1. [Jenny's secret message](https://www.codewars.com/kata/55225023e1be1ec8bc000390/haskell)
1. [John and Ann sign up for Codewars](https://www.codewars.com/kata/57591ef494aba64d14000526/haskell)
1. [Josephus Permutation](https://www.codewars.com/kata/5550d638a99ddb113e0000a2/haskell)
1. [Josephus Survivor](https://www.codewars.com/kata/555624b601231dc7a400017a/haskell)
1. [JSON Parser](https://www.codewars.com/kata/55aa170b54c32468c30000a9/haskell)
1. [k-Primes](https://www.codewars.com/kata/5726f813c8dcebf5ed000a6b/haskell)
1. [Kata Example Twist](https://www.codewars.com/kata/525c1a07bb6dda6944000031/haskell)
1. [Katastrophe!](https://www.codewars.com/kata/55a3cb91d1c9ecaa2900001b/haskell)
1. [Keep Hydrated!](https://www.codewars.com/kata/582cb0224e56e068d800003c/haskell)
1. [Know your ABCs](https://www.codewars.com/kata/54ba504e2804ced78a000170/haskell)
1. [L1: Set Alarm](https://www.codewars.com/kata/568dcc3c7f12767a62000038/haskell)
1. [Lagrange Interpolation](https://www.codewars.com/kata/52d4862dae18a44bf500016b/haskell)
1. [Land perimeter](https://www.codewars.com/kata/5839c48f0cf94640a20001d3/haskell)
1. [Largest 5 digit number in a series](https://www.codewars.com/kata/51675d17e0c1bed195000001/haskell)
1. [Largest Elements](https://www.codewars.com/kata/53d32bea2f2a21f666000256/haskell)
1. [Largest integer exponent](https://www.codewars.com/kata/59b139d69c56e8939700009d/haskell)
1. [Largest Number Arrangement](https://www.codewars.com/kata/59d902f627ee004281000160/haskell)
1. [Largest product in a series](https://www.codewars.com/kata/529872bdd0f550a06b00026e/haskell)
1. [Largest Square Inside A Circle](https://www.codewars.com/kata/5887a6fe0cfe64850800161c/haskell)
1. [Last](https://www.codewars.com/kata/541629460b198da04e000bb9/haskell)
1. [Last digit of a huge number](https://www.codewars.com/kata/5518a860a73e708c0a000027/haskell)
1. [Last digit of a large number](https://www.codewars.com/kata/5511b2f550906349a70004e1/haskell)
1. [Last digit symmetry](https://www.codewars.com/kata/59a9466f589d2af4c50001d8/haskell)
1. [Last digits of N^2 == N](https://www.codewars.com/kata/584dee06fe9c9aef810001e8/haskell)
1. [Least Common Multiple](https://www.codewars.com/kata/5259acb16021e9d8a60010af/haskell)
1. [Lensmaker](https://www.codewars.com/kata/54258ffb430ca2e4b5000239/haskell)
1. [Let's Play Darts!](https://www.codewars.com/kata/5870db16056584eab0000006/haskell)
1. [Letter Changes](https://www.codewars.com/kata/5530b10808541c24330000b4/haskell)
1. [Life without primes](https://www.codewars.com/kata/59f8750ac374cba8f0000033/haskell)
1. [List of Presents](https://www.codewars.com/kata/5a84d485742ba347b90006b7/haskell)
1. [Localize The Barycenter of a Triangle](https://www.codewars.com/kata/5601c5f6ba804403c7000004/haskell)
1. [Longest Common Subsequence](https://www.codewars.com/kata/52756e5ad454534f220001ef/haskell)
1. [Longest Consecutive Sequence of Squares](https://www.codewars.com/kata/5aa69e68ba1bb5ecdf000557/haskell)
1. [Longest vowel chain](https://www.codewars.com/kata/59c5f4e9d751df43cf000035/haskell)
1. [longest_palindrome](https://www.codewars.com/kata/54bb6f887e5a80180900046b/haskell)
1. [Looking for a benefactor](https://www.codewars.com/kata/569b5cec755dd3534d00000f/haskell)
1. [Lucas numbers](https://www.codewars.com/kata/55a7de09273f6652b200002e/haskell)
1. [lucky number](https://www.codewars.com/kata/55afed09237df73343000042/haskell)
1. [Lucky Tickets](https://www.codewars.com/kata/5843f66613ee50e56c0000b9/haskell)
1. [Magic Sum of 3s](https://www.codewars.com/kata/57193a349906afdf67000f50/haskell)
1. [Magnet particules in boxes](https://www.codewars.com/kata/56c04261c3fcf33f2d000534/haskell)
1. [Make a function that does arithmetic!](https://www.codewars.com/kata/583f158ea20cfcbeb400000a/haskell)
1. [Make a spiral](https://www.codewars.com/kata/534e01fbbb17187c7e0000c6/haskell)
1. [Make acronym](https://www.codewars.com/kata/57a60bad72292d3e93000a5a/haskell)
1. [Make all numbers negative](https://www.codewars.com/kata/57a20510cf1fa5bfc400095f/haskell)
1. [makeBackronym](https://www.codewars.com/kata/55805ab490c73741b7000064/haskell)
1. [MakeLowerCase](https://www.codewars.com/kata/57a059d753ba33229500001a/haskell)
1. [MakeUpperCase](https://www.codewars.com/kata/57a0556c7cb1f31ab3000ad7/haskell)
1. [Manhattan Distance](https://www.codewars.com/kata/52998bf8caa22d98b800003a/haskell)
1. [Master of Files ](https://www.codewars.com/kata/574bd867d277832448000adf/haskell)
1. [Max-min arrays](https://www.codewars.com/kata/5a090c4e697598d0b9000004/haskell)
1. [Maximum  subarray sum](https://www.codewars.com/kata/54521e9ec8e60bc4de000d6c/haskell)
1. [Maximum Length Difference](https://www.codewars.com/kata/5663f5305102699bad000056/haskell)
1. [Maze Runner](https://www.codewars.com/kata/58663693b359c4a6560001d6/haskell)
1. [Merged String Checker](https://www.codewars.com/kata/54c9fcad28ec4c6e680011aa/haskell)
1. [MergeSort "merge" function](https://www.codewars.com/kata/52336a4436e0b095d8000093/haskell)
1. [Mersenne Primes](https://www.codewars.com/kata/56af6e4198909ab73200013f/haskell)
1. [Micro Optimization: Digit Sum](https://www.codewars.com/kata/59a2af923203e8220b00008f/haskell)
1. [Min Factor Distance](https://www.codewars.com/kata/59b8614a5227dd64dc000008/haskell)
1. [Minimal Squarewave PCM Synthesizer](https://www.codewars.com/kata/581fc6055acfe5b0aa000155/haskell)
1. [Moduli number system](https://www.codewars.com/kata/54db15b003e88a6a480000b9/haskell)
1. [Molecule to atoms](https://www.codewars.com/kata/52f831fa9d332c6591000511/haskell)
1. [Monotone travel](https://www.codewars.com/kata/54466996990c921f90000d61/haskell)
1. [Move Zeros](https://www.codewars.com/kata/55c098aa8468f3b9030000f1/haskell)
1. [Move-To-Front Encoding](https://www.codewars.com/kata/54ce6115975ca685dd0005d5/haskell)
1. [Moves in squared strings (I)](https://www.codewars.com/kata/56dbe0e313c2f63be4000b25/haskell)
1. [Moves in squared strings (II)](https://www.codewars.com/kata/56dbe7f113c2f63570000b86/haskell)
1. [Moves in squared strings (III)](https://www.codewars.com/kata/56dbeec613c2f63be4000be6/haskell)
1. [Moves in squared strings (IV)](https://www.codewars.com/kata/56dbf59b0a10feb08c000227/haskell)
1. [Multi-tap Keypad Text Entry on an Old Mobile Phone](https://www.codewars.com/kata/54a2e93b22d236498400134b/haskell)
1. [Multiple of  index](https://www.codewars.com/kata/5a34b80155519e1a00000009/haskell)
1. [Multiples By Permutations II](https://www.codewars.com/kata/5ba178be875de960a6000187/haskell)
1. [Multiples of 3 and 5 redux](https://www.codewars.com/kata/54bb6ee72c4715684d0008f9/haskell)
1. [Multiples of 3 or 5](https://www.codewars.com/kata/514b92a657cdc65150000006/haskell)
1. [Multiples of Ten in a Sequence Which  Values  Climb Up](https://www.codewars.com/kata/561d54055e399e2f62000045/haskell)
1. [Multiply characters](https://www.codewars.com/kata/52e9aa89b5acdd26d3000127/haskell)
1. [Multiply the number](https://www.codewars.com/kata/5708f682c69b48047b000e07/haskell)
1. [Multiplying numbers as strings](https://www.codewars.com/kata/55911ef14065454c75000062/haskell)
1. [Mumbling](https://www.codewars.com/kata/5667e8f4e3f572a8f2000039/haskell)
1. [My smallest code interpreter (aka Brainf**k)](https://www.codewars.com/kata/526156943dfe7ce06200063e/haskell)
1. [Mysterious function](https://www.codewars.com/kata/55217af7ecb43366f8000f76/haskell)
1. [Mythical Heads and Tails](https://www.codewars.com/kata/5751aa92f2dac7695d000fb0/haskell)
1. [N-Point Crossover](https://www.codewars.com/kata/57339a5226196a7f90001bcf/haskell)
1. [N-th Fibonacci](https://www.codewars.com/kata/522551eee9abb932420004a0/haskell)
1. [Name Array Capping](https://www.codewars.com/kata/5356ad2cbb858025d800111d/haskell)
1. [Narcissistic Numbers ](https://www.codewars.com/kata/56b22765e1007b79f2000079/haskell)
1. [NATO Phonetic Alphabet](https://www.codewars.com/kata/54530f75699b53e558002076/haskell)
1. [Naughty or Nice?](https://www.codewars.com/kata/52a6b34e43c2484ac10000cd/haskell)
1. [Next Featured Number Higher than a Given Value](https://www.codewars.com/kata/56abc5e63c91630882000057/haskell)
1. [Next Palindromic Number.](https://www.codewars.com/kata/56a6ce697c05fb4667000029/haskell)
1. [Next Prime](https://www.codewars.com/kata/58e230e5e24dde0996000070/haskell)
1. [Next Version](https://www.codewars.com/kata/56c0ca8c6d88fdb61b000f06/haskell)
1. [NIM the game](https://www.codewars.com/kata/54120de842dff35232000195/haskell)
1. [NMEA checksum](https://www.codewars.com/kata/54249c6bf132dcc661000495/haskell)
1. [No oddities here](https://www.codewars.com/kata/51fd6bc82bc150b28e0000ce/haskell)
1. [No yelling!](https://www.codewars.com/kata/587a75dbcaf9670c32000292/haskell)
1. [No zeros for heros](https://www.codewars.com/kata/570a6a46455d08ff8d001002/haskell)
1. [Non-even substrings](https://www.codewars.com/kata/59da47fa27ee00a8b90000b4/haskell)
1. [noobCode 01: SUPERSIZE ME.... or rather, this integer! ](https://www.codewars.com/kata/5709bdd2f088096786000008/haskell)
1. [Nth Root of a Number](https://www.codewars.com/kata/5520714decb43308ea000083/haskell)
1. [Nth Root of a Number Redux](https://www.codewars.com/kata/552679ea44a9e400b600124f/haskell)
1. [Number climber](https://www.codewars.com/kata/559760bae64c31556c00006b/haskell)
1. [Number factors](https://www.codewars.com/kata/57a19defbb994481c40001bd/haskell)
1. [Number Of Occurrences](https://www.codewars.com/kata/52829c5fe08baf7edc00122b/haskell)
1. [Number of People in the Bus](https://www.codewars.com/kata/5648b12ce68d9daa6b000099/haskell)
1. [Number of permutations without repetitions](https://www.codewars.com/kata/571bff6082661c8a11000823/haskell)
1. [Number of Rectangles in a Grid](https://www.codewars.com/kata/556cebcf7c58da564a000045/haskell)
1. [Number of trailing zeros of N!](https://www.codewars.com/kata/52f787eb172a8b4ae1000a34/haskell)
1. [Number Pairs](https://www.codewars.com/kata/563b1f55a5f2079dc100008a/haskell)
1. [Number toString](https://www.codewars.com/kata/53934feec44762736c00044b/haskell)
1. [Number-Star ladder](https://www.codewars.com/kata/5631213916d70a0979000066/haskell)
1. [Numbers and its Reversal Having Same Prime Factors.](https://www.codewars.com/kata/55ea170313b76622b3000014/haskell)
1. [Numbers in strings](https://www.codewars.com/kata/59dd2c38f703c4ae5e000014/haskell)
1. [Numbers of Letters of Numbers](https://www.codewars.com/kata/599febdc3f64cd21d8000117/haskell)
1. [Numbers that are a power  of their  sum of  digits](https://www.codewars.com/kata/55f4e56315a375c1ed000159/haskell)
1. [Numbers Which Sum of Powers of Its Digits Is The Same Number](https://www.codewars.com/kata/560a4962c0cc5c2a16000068/haskell)
1. [Numbers with this digit inside](https://www.codewars.com/kata/57ad85bb7cb1f3ae7c000039/haskell)
1. [Odd + Even = Odd? Prove it!](https://www.codewars.com/kata/599d973255342a0ce400009b/haskell)
1. [Odd Not Prime](https://www.codewars.com/kata/5a9996fa8e503f2b4a002e7a/haskell)
1. [Odd or Even?](https://www.codewars.com/kata/5949481f86420f59480000e7/haskell)
1. [Odd-heavy Array](https://www.codewars.com/kata/59c7e477dcc40500f50005c7/haskell)
1. [One function, many arguments: Haskell style.](https://www.codewars.com/kata/599aed42b9712e1afe000014/haskell)
1. [Online RPG: player to qualifying stage?](https://www.codewars.com/kata/55849d76acd73f6cc4000087/haskell)
1. [Open Knight's Tour problem](https://www.codewars.com/kata/58599c35994864e9ee00017f/haskell)
1. [Operations with sequence](https://www.codewars.com/kata/596ddaccdd42c1cf0e00005c/haskell)
1. [Operator Parser](https://www.codewars.com/kata/5842777813ee50ef38000020/haskell)
1. [Opposite number](https://www.codewars.com/kata/56dec885c54a926dcd001095/haskell)
1. [Opposites Attract](https://www.codewars.com/kata/555086d53eac039a2a000083/haskell)
1. [Ordered Count of Characters](https://www.codewars.com/kata/57a6633153ba33189e000074/haskell)
1. [Ordinary Ordered Objects](https://www.codewars.com/kata/544a247518b8e08af2000251/haskell)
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
1. ~~[Sorting lists by length and lexicographically](https://www.codewars.com/kata/542712c3a16825621e000b65/haskell)~~ Updated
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
1. [Sure, but can you SKI? (I)](https://www.codewars.com/kata/5a02dccf32b8b988120000da/haskell)
1. [Surrounding Primes for a value](https://www.codewars.com/kata/560b8d7106ede725dd0000e2/haskell)
1. [Swap the head and the tail](https://www.codewars.com/kata/5a34f087c5e28462d9000082/haskell)
1. [Swapping values (Revamped!)](https://www.codewars.com/kata/5956a69343e2a8e67b00000a/haskell)
1. [Symbols counted ](https://www.codewars.com/kata/59ddeeb2fc3c49186f00009c/haskell)
1. [T.T.T.27: Four piles of apples](https://www.codewars.com/kata/57aae4facf1fa57b3300005d/haskell)
1. [Tail Swap](https://www.codewars.com/kata/5868812b15f0057e05000001/haskell)
1. [Take a Number And Sum  Its Digits Raised To The Consecutive Powers And ....¡Eureka!!](https://www.codewars.com/kata/5626b561280a42ecc50000d1/haskell)
1. [Take a Ten Minute Walk](https://www.codewars.com/kata/54da539698b8a2ad76000228/haskell)
1. [Tank Truck](https://www.codewars.com/kata/55f3da49e83ca1ddae0000ad/haskell)
1. [Target Date](https://www.codewars.com/kata/569218bc919ccba77000000b/haskell)
1. [Tarot Score](https://www.codewars.com/kata/5868022b36959fa4a4000527/haskell)
1. [Tcegilmopyya](https://www.codewars.com/kata/58a26a8e0fd6ed635e000032/haskell)
1. [Temperature analysis I](https://www.codewars.com/kata/588e0f11b7b4a5b373000041/haskell)
1. [Template Haskell: Tuple maker](https://www.codewars.com/kata/59c6fa2886a6fd5f820000b4/haskell)
1. [Ten-Pin Bowling](https://www.codewars.com/kata/5531abe4855bcc8d1f00004c/haskell)
1. [Testing 1-2-3](https://www.codewars.com/kata/54bf85e3d5b56c7a05000cf9/haskell)
1. [Text align justify](https://www.codewars.com/kata/537e18b6147aa838f600001b/haskell)
1. [That's mean](https://www.codewars.com/kata/54b709b811ac249fdb000296/haskell)
1. [The 'if' function](https://www.codewars.com/kata/54147087d5c2ebe4f1000805/haskell)
1. [The Arpeggiator](https://www.codewars.com/kata/563c823393305ec84e000048/haskell)
1. [The Coins of Ter | Round to the Next N](https://www.codewars.com/kata/55d38b959f9c33f3fb00007d/haskell)
1. [The dropWhile Function](https://www.codewars.com/kata/54f9c37106098647f400080a/haskell)
1. [The Enigma Machine - Part 1: The Plugboard](https://www.codewars.com/kata/5523b97ac8f5025c45000900/haskell)
1. [The fusc function  -- Part 1](https://www.codewars.com/kata/570409d3d80ec699af001bf9/haskell)
1. [The fusc function -- Part 2](https://www.codewars.com/kata/57040e445a726387a1001cf7/haskell)
1. [The Hashtag Generator](https://www.codewars.com/kata/52449b062fb80683ec000024/haskell)
1. [The highest profit wins!](https://www.codewars.com/kata/559590633066759614000063/haskell)
1. [The Hunger Games - Zoo Disaster!](https://www.codewars.com/kata/5902bc7aba39542b4a00003d/haskell)
1. [The maximum sum value of ranges -- Challenge version](https://www.codewars.com/kata/583d171f28a0c04b7c00009c/haskell)
1. [The maximum sum value of ranges -- Simple version](https://www.codewars.com/kata/583d10c03f02f41462000137/haskell)
1. [The Millionth Fibonacci Kata](https://www.codewars.com/kata/53d40c1e2f13e331fc000c26/haskell)
1. [The most imperative functional language?](https://www.codewars.com/kata/5453af58e6c920858d000823/haskell)
1. [The observed PIN](https://www.codewars.com/kata/5263c6999e0f40dee200059d/haskell)
1. [The position of a digital string in a infinite digital string](https://www.codewars.com/kata/582c1092306063791c000c00/haskell)
1. [The Shell Game](https://www.codewars.com/kata/546a3fea8a3502302a000cd2/haskell)
1. [The Student and the Fizzled Calculator (Check whether a product is smaller than a certain number)](https://www.codewars.com/kata/551d9695bf4e5283c70005b9/haskell)
1. [The Tale of Two Zeros](https://www.codewars.com/kata/563c39f92f7bed9572000011/haskell)
1. [They say that only the name is long enough to attract attention. They also said that only a simple Kata will have someone to solve it. This is a sadly story #1: Are they opposite?](https://www.codewars.com/kata/574b1916a3ebd6e4fa0012e7/haskell)
1. [Thinking & Testing : Incomplete string](https://www.codewars.com/kata/56d9292cc11bcc3629000533/haskell)
1. [Thinking & Testing : Something capitalized](https://www.codewars.com/kata/56d93f249c844788bc000002/haskell)
1. [Thinking & Testing : True or False](https://www.codewars.com/kata/56d931ecc443d475d5000003/haskell)
1. [Thinking & Testing : Uniq or not Uniq](https://www.codewars.com/kata/56d949281b5fdc7666000004/haskell)
1. [Thinking & Testing: A and B?](https://www.codewars.com/kata/56d904db9963e9cf5000037d/haskell)
1. [Three added Characters](https://www.codewars.com/kata/5971b219d5db74843a000052/haskell)
1. [Tiny Three-Pass Compiler](https://www.codewars.com/kata/5265b0885fda8eac5900093b/haskell)
1. [Title Case](https://www.codewars.com/kata/5202ef17a402dd033c000009/haskell)
1. [ToLeetSpeak](https://www.codewars.com/kata/57c1ab3949324c321600013f/haskell)
1. [Tongues](https://www.codewars.com/kata/52763db7cffbc6fe8c0007f8/haskell)
1. [Tortoise racing](https://www.codewars.com/kata/55e2adece53b4cdcb900006c/haskell)
1. [Total increasing or decreasing numbers up to a power of 10](https://www.codewars.com/kata/55b195a69a6cc409ba000053/haskell)
1. [transform an array into a string](https://www.codewars.com/kata/59a602dc57019008d900004e/haskell)
1. [Translate DNA  in 6 frames](https://www.codewars.com/kata/5708ef48fe2d018413000776/haskell)
1. [Transportation on vacation ](https://www.codewars.com/kata/568d0dd208ee69389d000016/haskell)
1. [Triangle number check](https://www.codewars.com/kata/557e8a141ca1f4caa70000a6/haskell)
1. [Triangular Treasure](https://www.codewars.com/kata/525e5a1cb735154b320002c8/haskell)
1. [Tribonacci Sequence](https://www.codewars.com/kata/556deca17c58da83c00002db/haskell)
1. [Trim a String](https://www.codewars.com/kata/526e8de0512511429e000006/haskell)
1. [Trimming a string](https://www.codewars.com/kata/563fb342f47611dae800003c/haskell)
1. [Tube strike options calculator](https://www.codewars.com/kata/568ade64cfd7a55d9300003e/haskell)
1. [Twice linear](https://www.codewars.com/kata/5672682212c8ecf83e000050/haskell)
1. [Twin Prime](https://www.codewars.com/kata/59b7ae14bf10a402d40000f3/haskell)
1. [Two Joggers](https://www.codewars.com/kata/5274d9d3ebc3030802000165/haskell)
1. [Two to One](https://www.codewars.com/kata/5656b6906de340bd1b0000ac/haskell)
1. [Type Transpiler](https://www.codewars.com/kata/59a6949d398b5d6aec000007/haskell)
1. [Unfinished Loop -  Bug Fixing #1](https://www.codewars.com/kata/55c28f7304e3eaebef0000da/haskell)
1. [Unique digit sequence](https://www.codewars.com/kata/599688d0e2800dda4e0001b0/haskell)
1. [Unique Pairs](https://www.codewars.com/kata/540c013634e6bac0350000a5/haskell)
1. [Unique string characters](https://www.codewars.com/kata/5a262cfb8f27f217f700000b/haskell)
1. [Unique Sum](https://www.codewars.com/kata/56b1eb19247c01493a000065/haskell)
1. [Unix command line `ls -l`  extract the file type. ](https://www.codewars.com/kata/5822b65bb81f702016000026/haskell)
1. [Unlucky Days](https://www.codewars.com/kata/56eb0be52caf798c630013c0/haskell)
1. [up AND down](https://www.codewars.com/kata/56cac350145912e68b0006f0/haskell)
1. [Upper <body> Strength](https://www.codewars.com/kata/571640812ad763313600132b/haskell)
1. [Uppercase all vowels](https://www.codewars.com/kata/57a1e23853ba339caf001000/haskell)
1. [Upside down numbers](https://www.codewars.com/kata/59f7597716049833200001eb/haskell)
1. [Valid Braces](https://www.codewars.com/kata/5277c8a221e209d3f6000b56/haskell)
1. [Valid Parentheses](https://www.codewars.com/kata/52774a314c2333f0a7000688/haskell)
1. [Valid Phone Number](https://www.codewars.com/kata/525f47c79f2f25a4db000025/haskell)
1. [Validate Credit Card Number](https://www.codewars.com/kata/5418a1dd6d8216e18a0012b2/haskell)
1. [Vampire Numbers](https://www.codewars.com/kata/54d418bd099d650fa000032d/haskell)
1. [Vasya and System of Equations](https://www.codewars.com/kata/556eed2836b302917b0000a3/haskell)
1. [Volume of a Cuboid](https://www.codewars.com/kata/58261acb22be6e2ed800003a/haskell)
1. [Vonhyou's Math Class!](https://www.codewars.com/kata/5a5191208803859da10001a7/haskell)
1. [Vowel Count](https://www.codewars.com/kata/54ff3102c1bad923760001f3/haskell)
1. [Vowel one](https://www.codewars.com/kata/580751a40b5a777a200000a1/haskell)
1. [Vowel remover](https://www.codewars.com/kata/5547929140907378f9000039/haskell)
1. [Vowel-consonant lexicon](https://www.codewars.com/kata/59cf8bed1a68b75ffb000026/haskell)
1. [Waiting room](https://www.codewars.com/kata/542f0c36d002f8cd8a0005e5/haskell)
1. [Walter's miraculous FizzBuzz factory](https://www.codewars.com/kata/5645d1a4d907bd6009000052/haskell)
1. [Waring's problem](https://www.codewars.com/kata/54c9fa0c7120b55bb500021b/haskell)
1. [Watermelon](https://www.codewars.com/kata/55192f4ecd82ff826900089e/haskell)
1. [Wave Sorting](https://www.codewars.com/kata/596f28fd9be8ebe6ec0000c1/haskell)
1. [Weight for weight](https://www.codewars.com/kata/55c6126177c9441a570000cc/haskell)
1. [Weight of its Contents](https://www.codewars.com/kata/53921994d8f00b93df000bea/haskell)
1. [Weird prime generator](https://www.codewars.com/kata/562b384167350ac93b00010c/haskell)
1. [WeIrD StRiNg CaSe](https://www.codewars.com/kata/52b757663a95b11b3d00062d/haskell)
1. [Welcome to the City](https://www.codewars.com/kata/5302d846be2a9189af0001e4/haskell)
1. [What's a Perfect Power  anyway?](https://www.codewars.com/kata/54d4c8b08776e4ad92000835/haskell)
1. [What's up next?](https://www.codewars.com/kata/542ebbdb494db239f8000046/haskell)
1. [When greatest is less than smallest](https://www.codewars.com/kata/55f2a1c2cb3c95af75000045/haskell)
1. [When Sigma1 Function Has Equals Values For an Integer and Its Reversed One](https://www.codewars.com/kata/5619dbc22e69620e5a000010/haskell)
1. [Where my anagrams at?](https://www.codewars.com/kata/523a86aa4230ebb5420001e1/haskell)
1. [Which are  in?](https://www.codewars.com/kata/550554fd08b86f84fe000a58/haskell)
1. [Which string is worth more?](https://www.codewars.com/kata/5840586b5225616069000001/haskell)
1. [Who likes it?](https://www.codewars.com/kata/5266876b8f4bf2da9b000362/haskell)
1. [Width-Height Ratio](https://www.codewars.com/kata/55486cb94c9d3251560000ff/haskell)
1. [Wind component calculation](https://www.codewars.com/kata/542c1a6b25808b0e2600017c/haskell)
1. [Wood Cut](https://www.codewars.com/kata/583dbc028bbc0446f500032b/haskell)
1. [Word a10n (abbreviation)](https://www.codewars.com/kata/5375f921003bf62192000746/haskell)
1. [Word Segmentation](https://www.codewars.com/kata/582cff1e37c5585e1400000e/haskell)
1. [Word values](https://www.codewars.com/kata/598d91785d4ce3ec4f000018/haskell)
1. [Wordify an integer](https://www.codewars.com/kata/553a2461098c64ae53000041/haskell)
1. [Words to sentence](https://www.codewars.com/kata/57a06005cf1fa5fbd5000216/haskell)
1. [Write Number in Expanded Form](https://www.codewars.com/kata/5842df8ccbd22792a4000245/haskell)
1. [Write your own multiplication function](https://www.codewars.com/kata/55988922d24a02ccd0000063/haskell)
1. [Writing applicative parsers from scratch](https://www.codewars.com/kata/54f1fdb7f29358dd1f00015d/haskell)
1. [You Can't Code Under Pressure #1](https://www.codewars.com/kata/53ee5429ba190077850011d4/haskell)
1. [You Shall Not Parse!](https://www.codewars.com/kata/547b51dcd587f852e4000ad6/haskell)
1. [You're a square!](https://www.codewars.com/kata/54c27a33fb7da0db0100040e/haskell)
1. [Your order,  please](https://www.codewars.com/kata/55c45be3b2079eccff00010f/haskell)
1. [Your Ride Is Here](https://www.codewars.com/kata/55491e9e50f2fc92f3000074/haskell)

---

### Superpower (10K honor?) needed

1. [Are You Playing Banjo?](https://www.codewars.com/kata/53af2b8861023f1d88000832/haskell)
1. [Arithmetic Sequence!](https://www.codewars.com/kata/540f8a19a7d43d24ac001018/haskell)
1. [Array.diff](https://www.codewars.com/kata/523f5d21c841566fde000009/haskell)
1. [Categorize New Member](https://www.codewars.com/kata/5502c9e7b3216ec63c0001aa/haskell)
1. [Arithmetic List!](https://www.codewars.com/kata/541da001259d9ca85d000688/haskell)
1. [Complementary DNA](https://www.codewars.com/kata/554e4a2f232cdd87d9000038/haskell)
1. [Convert a Number to a String!](https://www.codewars.com/kata/5265326f5fda8eb1160004c8/haskell)
1. [Convert boolean values to strings 'Yes' or 'No'.](https://www.codewars.com/kata/53369039d7ab3ac506000467/haskell)

---

### Unlocking needed

Even if "allow contributors" is enabled in the kata, being a *new* contributor on an approved kata requires an open issue or suggestion for a week. This is so-called "unlocking". The katas in this section have a suggestion already raised, and are expected to be unlocked after a week (168 hours).

1. [A+B=B+A? Prove it!](https://www.codewars.com/kata/59db393bc1596bd2b700007f/haskell)
1. [Challenge Fun #12: Visible Points](https://www.codewars.com/kata/58a6b5f28c08b1e9c40001e7/haskell)
1. [Challenge Fun #14: Target Game](https://www.codewars.com/kata/58acf858154165363c00004e/haskell)
1. [Challenge Fun #15: Number Of Decodings](https://www.codewars.com/kata/58afab67a9c97af7e8000071/haskell)
1. [Challenge Fun #4: Maximum Sum](https://www.codewars.com/kata/589584c0f780ed726b0000c8/haskell)
1. [Char Code Calculation](https://www.codewars.com/kata/57f75cc397d62fc93d000059/haskell)
1. [Check digit](https://www.codewars.com/kata/5a2e8c0955519e54bf0000bd/haskell)
1. [Christmas mission: Distribute gifts #2](https://www.codewars.com/kata/584f6da5ddf34867fc000048/haskell)
1. [Christmas mission: Distribute gifts #3](https://www.codewars.com/kata/584e4cfee82520410f000001/haskell)
1. [Christmas mission: Distribute gifts #4](https://www.codewars.com/kata/5850bff5b76e6599aa00011a/haskell)
1. [Christmas mission: Distribute gifts #5](https://www.codewars.com/kata/584f7b27d8912ab46e0000d5/haskell)
1. [Clocky Mc Clock-Face](https://www.codewars.com/kata/59752e1f064d1261cb0000ec/haskell)
1. [Closest and Smallest](https://www.codewars.com/kata/5868b2de442e3fb2bb000119/haskell)
1. [Coding 3min : Count animals](https://www.codewars.com/kata/571249a0159cde165f00088a/haskell)
1. [Fastest Code : Count animals](https://www.codewars.com/kata/57121e6fcdbf63eb94000e51/haskell)
1. [Coding with Squared Strings](https://www.codewars.com/kata/56fcc393c5957c666900024d/haskell)
1. [Collatz](https://www.codewars.com/kata/5286b2e162056fd0cb000c20/haskell)
1. [Common array elements](https://www.codewars.com/kata/5a6225e5d8e145b540000127/haskell)
1. [Composing squared strings](https://www.codewars.com/kata/56f253dd75e340ff670002ac/haskell)
1. [Conference Traveller](https://www.codewars.com/kata/56f5594a575d7d3c0e000ea0/haskell)
1. [Consecutive k-Primes](https://www.codewars.com/kata/573182c405d14db0da00064e/haskell)
1. [Consonant value](https://www.codewars.com/kata/59c633e7dcc4053512000073/haskell)
1. [Constrained GCD](https://www.codewars.com/kata/59f61aada01431e8c200008d/haskell)
1. [Convert a String to a Number!](https://www.codewars.com/kata/544675c6f971f7399a000e79/haskell)
1. [Convert all the cases!](https://www.codewars.com/kata/59be8c08bf10a49a240000b1/haskell)

---

### Translation submitted

1. [1/n- Cycle](https://www.codewars.com/kata/5a057ec846d843c81a0000ad/haskell)
1. [A Rule of Divisibility by 13](https://www.codewars.com/kata/564057bc348c7200bd0000ff/haskell)
1. [A small difference](https://www.codewars.com/kata/580b746830f829e46400001e/haskell)

---

### Resolved

1. ~~[(Ready for) Prime Time](https://www.codewars.com/kata/521ef596c106a935c0000519/haskell)~~
1. ~~[254 shades of grey](https://www.codewars.com/kata/54d22119beeaaaf663000024/haskell)~~
1. ~~[8 towers](https://www.codewars.com/kata/535bea76cdbf50281a00004c/haskell)~~
1. ~~[A disguised sequence (I)](https://www.codewars.com/kata/563f0c54a22b9345bf000053/haskell)~~
1. ~~[A function within a function](https://www.codewars.com/kata/53844152aa6fc137d8000589/haskell)~~
1. ~~[A Gift Well Spent](https://www.codewars.com/kata/54554846126a002d5b000854/haskell)~~
1. ~~[A Rule of Divisibility by 7](https://www.codewars.com/kata/55e6f5e58f7817808e00002e/haskell)~~
1. ~~[Ackermann Function ](https://www.codewars.com/kata/53ad69892a27079b34000bd9/haskell)~~
1. ~~[Adding ordinal indicator suffixes to numbers](https://www.codewars.com/kata/52dca71390c32d8fb900002b/haskell)~~
1. ~~[Adjacent pairs in a string](https://www.codewars.com/kata/5245a9138ca049e9a10007b8/haskell)~~
1. ~~[Alan Partridge I - Partridge Watch](https://www.codewars.com/kata/5808c8eff0ed4210de000008/haskell)~~
1. ~~[Alan Partridge II - Apple Turnover](https://www.codewars.com/kata/580a094553bd9ec5d800007d/haskell)~~
1. ~~[All Inclusive?](https://www.codewars.com/kata/5700c9acc1555755be00027e/haskell)~~
1. ~~[All Star Code Challenge #1](https://www.codewars.com/kata/5863f97fb3a675d9a700003f/haskell)~~
1. ~~[All unique](https://www.codewars.com/kata/553e8b195b853c6db4000048/haskell)~~
1. ~~[Almost Even](https://www.codewars.com/kata/529e2e1f16cb0fcccb000a6b/haskell)~~
1. ~~[All, None & Any](https://www.codewars.com/kata/54589f3b52756d34d6000158/haskell)~~
1. ~~[Alphabet symmetry](https://www.codewars.com/kata/59d9ff9f7905dfeed50000b0/haskell)~~
1. ~~[Alphabetize a list by the nth character ](https://www.codewars.com/kata/54eea36b7f914221eb000e2f/haskell)~~
1. ~~[Alternate capitalization](https://www.codewars.com/kata/59cfc000aeb2844d16000075/haskell)~~
1. ~~[Alternate case](https://www.codewars.com/kata/57a62154cf1fa5b25200031e/haskell)~~
1. ~~[altERnaTIng cAsE <=> ALTerNAtiNG CaSe](https://www.codewars.com/kata/56efc695740d30f963000557/haskell)~~
1. ~~[Anagram Detection](https://www.codewars.com/kata/529eef7a9194e0cbc1000255/haskell)~~
1. ~~[Anagram or not](https://www.codewars.com/kata/546274b0eaa31f79c9000d5d/haskell)~~
1. ~~[Another one down—the Survival of the Fittest!](https://www.codewars.com/kata/563ce9b8b91d25a5750000b6/haskell)~~
1. ~~[Are the brackets balanced?](https://www.codewars.com/kata/554e6241d665537588000079/haskell)~~
1. ~~[Are the numbers in order?](https://www.codewars.com/kata/56b7f2f3f18876033f000307/haskell)~~
1. ~~[Are there doubles?](https://www.codewars.com/kata/56a24b4d9f3671584d000039/haskell)~~
1. ~~[Are we alternate?](https://www.codewars.com/kata/59325dc15dbb44b2440000af/haskell)~~
1. ~~[Area of a Circle](https://www.codewars.com/kata/537baa6f8f4b300b5900106c/haskell)~~
1. ~~[Array  combinations](https://www.codewars.com/kata/59e66e48fc3c499ec5000103/haskell)~~
1. ~~[Array plus array](https://www.codewars.com/kata/5a2be17aee1aaefe2a000151/haskell)~~
1. ~~[Arrays of Lists of Sets ](https://www.codewars.com/kata/5a296b571f7f70b0b3000100/haskell)~~
1. ~~[Are all elements equal?](https://www.codewars.com/kata/5963caa2cb97be79630000c0/haskell)~~
1. ~~[Are all elements equal? (Infinity version)](https://www.codewars.com/kata/59dce15af703c42af6000035/haskell)~~
1. ~~[Longest Common Subsequence (Performance version)](https://www.codewars.com/kata/593ff8b39e1cc4bae9000070/haskell)~~
1. ~~[Are they the "same"?](https://www.codewars.com/kata/550498447451fbbd7600041c/haskell)~~
1. ~~[Caesar Cipher Sorting](https://www.codewars.com/kata/5483b69b48cf540cfc000119/haskell)~~
1. ~~[Make the Deadfish swim.](https://www.codewars.com/kata/51e0007c1f9378fa810002a9/haskell)~~
1. ~~[Contamination #1 -String-](https://www.codewars.com/kata/596fba44963025c878000039/haskell)~~
1. ~~[Simple Fun #341: Minimum Bonus](https://www.codewars.com/kata/595ef0c7458ad5facc000019/haskell)~~
1. ~~[Brace expansion](https://www.codewars.com/kata/597f11f61fe82a80c200002c/haskell)~~
1. ~~[Simple SQL Engine](https://www.codewars.com/kata/5451712ea8a825a74f000863/haskell)~~
1. ~~[Cut the cake](https://www.codewars.com/kata/586214e1ef065414220000a8/haskell)~~
1. ~~[Backspaces in string](https://www.codewars.com/kata/5727bb0fe81185ae62000ae3/haskell)~~
1. ~~[Backwards Read Primes](https://www.codewars.com/kata/5539fecef69c483c5a000015/haskell)~~
1. ~~[Banker's Plan](https://www.codewars.com/kata/56445c4755d0e45b8c00010a/haskell)~~
1. ~~[Base Conversion](https://www.codewars.com/kata/526a569ca578d7e6e300034e/haskell)~~
1. ~~[Basic variable assignment](https://www.codewars.com/kata/50ee6b0bdeab583673000025/haskell)~~
1. ~~[Begin your day with a challenge, but an easy one.](https://www.codewars.com/kata/5873b2010565844b9100026d/haskell)~~
1. ~~[Beginner - Lost Without a Map](https://www.codewars.com/kata/57f781872e3d8ca2a000007e/haskell)~~
1. ~~[Beginner Series #4 Cockroach](https://www.codewars.com/kata/55fab1ffda3e2e44f00000c6/haskell)~~
1. ~~[Best Parking Spot](https://www.codewars.com/kata/5859aaf04facfeb0d4002051/haskell)~~
1. ~~[Best travel](https://www.codewars.com/kata/55e7280b40e1c4a06d0000aa/haskell)~~
1. ~~[Bin to Decimal](https://www.codewars.com/kata/57a5c31ce298a7e6b7000334/haskell)~~
1. ~~[Binary multiplication.](https://www.codewars.com/kata/596a81352240711f3b00006e/haskell)~~
1. ~~[Binary scORe](https://www.codewars.com/kata/56cafdabc8cfcc3ad4000a2b/haskell)~~
1. ~~[Binary sXORe](https://www.codewars.com/kata/56d3e702fc231fdf72001779/haskell)~~
1. ~~[Binary Tree Traversal](https://www.codewars.com/kata/5268956c10342831a8000135/haskell)~~
1. ~~[Bouncing Balls](https://www.codewars.com/kata/5544c7a5cb454edb3c000047/haskell)~~
1. ~~[Braking well](https://www.codewars.com/kata/565c0fa6e3a7d39dee000125/haskell)~~
1. ~~[Break camelCase](https://www.codewars.com/kata/5208f99aee097e6552000148/haskell)~~
1. ~~[Breaking chocolate problem](https://www.codewars.com/kata/534ea96ebb17181947000ada/haskell)~~
1. ~~[Breaking into words](https://www.codewars.com/kata/552fd698ac49561baf00006e/haskell)~~
1. ~~[Build a pile of Cubes](https://www.codewars.com/kata/5592e3bd57b64d00f3000047/haskell)~~
1. ~~[Build Tower](https://www.codewars.com/kata/576757b1df89ecf5bd00073b/haskell)~~
1. ~~[Building blocks](https://www.codewars.com/kata/55b75fcf67e558d3750000a3/haskell)~~
1. ~~[Burrows-Wheeler-Transformation](https://www.codewars.com/kata/54ce4c6804fcc440a1000ecb/haskell)~~
1. ~~[Buying a car](https://www.codewars.com/kata/554a44516729e4d80b000012/haskell)~~
1. ~~[By the Power Set of Castle Grayskull](https://www.codewars.com/kata/53d3173cf4eb7605c10001a8/haskell)~~
1. ~~[Sum of list of Integer Just's and Nothing's](https://www.codewars.com/kata/57da7f901b5ff148ad00030d/haskell)~~
1. ~~[Caffeine Script](https://www.codewars.com/kata/5434283682b0fdb0420000e6/haskell)~~
1. ~~[Calculate average ](https://www.codewars.com/kata/57a2013acf1fa5bfc4000921/haskell)~~
1. ~~[Calculate BMI](https://www.codewars.com/kata/57a429e253ba3381850000fb/haskell)~~
1. ~~[Calculate mean and concatenate string](https://www.codewars.com/kata/56f7493f5d7c12d1690000b6/haskell)~~
1. ~~[Calculate number of inversions in array](https://www.codewars.com/kata/537529f42993de0e0b00181f/haskell)~~
1. ~~[Calculate String Rotation](https://www.codewars.com/kata/5596f6e9529e9ab6fb000014/haskell)~~
1. ~~[Calculate the function f(x) for a simple linear sequence (Easy)](https://www.codewars.com/kata/5476f4ca03810c0fc0000098/haskell)~~
1. ~~[Calculate the Harmonic Conjugated Point of a Triplet  of Aligned Points](https://www.codewars.com/kata/5600e00e42bcb7b9dc00014e/haskell)~~
1. ~~[Calculator](https://www.codewars.com/kata/5235c913397cbf2508000048/haskell)~~
1. ~~[CamelCase Method](https://www.codewars.com/kata/587731fda577b3d1b0001196/haskell)~~
1. ~~[Can you get the loop ?](https://www.codewars.com/kata/52a89c2ea8ddc5547a000863/haskell)~~
1. ~~[Car Depreciation](https://www.codewars.com/kata/55521d28f790f6d92d0001ab/haskell)~~
1. ~~[Cartesian coordinates from degree angle](https://www.codewars.com/kata/555f43d8140a6df1dd00012b/haskell)~~
1. ~~[Case swapping](https://www.codewars.com/kata/5590961e6620c0825000008f/haskell)~~
1. ~~[Catching Car Mileage Numbers](https://www.codewars.com/kata/52c4dd683bfd3b434c000292/haskell)~~
1. ~~[Century From Year](https://www.codewars.com/kata/5a3fe3dde1ce0e8ed6000097/haskell)~~
1. ~~[1's, 0's and wildcards](https://www.codewars.com/kata/588f3e0dfa74475a2600002a/haskell)~~
1. ~~[A man, a plan, a canal, Panama!](https://www.codewars.com/kata/54b478163b3d7632d10001c6/haskell)~~
1. ~~[A simple English to Japanese transliterator](https://www.codewars.com/kata/54c3ff09f3883230ac000689/haskell)~~
1. ~~[Abbreviate a Two Word Name](https://www.codewars.com/kata/57eadb7ecd143f4c9c0000a3/haskell)~~
1. ~~[Alan Partridge III - London](https://www.codewars.com/kata/580a41b6d6df740d6100030c/haskell)~~
1. ~~[All Balanced Parentheses](https://www.codewars.com/kata/5426d7a2c2c7784365000783/haskell)~~
1. ~~[All Star Code Challenge #16](https://www.codewars.com/kata/586566b773bd9cbe2b000013/haskell)~~
1. ~~[Alphabetic Anagrams](https://www.codewars.com/kata/53e57dada0cb0400ba000688/haskell)~~
1. ~~[Alternate Square Sum](https://www.codewars.com/kata/559d7951ce5e0da654000073/haskell)~~
1. ~~[Alternating Loops](https://www.codewars.com/kata/55e529bf6c6497394a0000b5/haskell)~~
1. ~~[Are arrow functions odd?](https://www.codewars.com/kata/559f80b87fa8512e3e0000f5/haskell)~~
1. ~~[Character Concatenation](https://www.codewars.com/kata/55147ff29cd40b43c600058b/haskell)~~
1. ~~[Character Counter](https://www.codewars.com/kata/56786a687e9a88d1cf00005d/haskell)~~
1. ~~[Character with longest consecutive repetition](https://www.codewars.com/kata/586d6cefbcc21eed7a001155/haskell)~~
1. ~~[Array element parity](https://www.codewars.com/kata/5a092d9e46d843b9db000064/haskell)~~
1. ~~[Array reduction](https://www.codewars.com/kata/5a6761be145c4691ee000090/haskell)~~
1. ~~[Averages of numbers](https://www.codewars.com/kata/57d2807295497e652b000139/haskell)~~
1. ~~[Ball Upwards](https://www.codewars.com/kata/566be96bb3174e155300001b/haskell)~~
1. ~~[Base64 Numeric Translator](https://www.codewars.com/kata/5632e12703e2037fa7000061/haskell)~~
1. ~~[Beginner Series #5 Triangular Numbers](https://www.codewars.com/kata/56d0a591c6c8b466ca00118b/haskell)~~
1. ~~[Checkerboard Generation](https://www.codewars.com/kata/53dc08fa8a0c93229400023b/haskell)~~
1. ~~[Checkered Board](https://www.codewars.com/kata/5650f1a6075b3284120000c0/haskell)~~
1. ~~[Checking Groups](https://www.codewars.com/kata/54b80308488cb6cd31000161/haskell)~~
1. ~~[Christmas mission: Distribute gifts #1](https://www.codewars.com/kata/584ed874bbf24eb9490001e5/haskell)~~
1. ~~[Church numbers](https://www.codewars.com/kata/546dbd81018e956b51000077/haskell)~~
1. ~~[Church Numbers - Add, Multiply, Exponents](https://www.codewars.com/kata/55c0c452de0056d7d800004d/haskell)~~
1. ~~[Church numbers: find the predecessor and subtract](https://www.codewars.com/kata/546ed19635a6610900000aa1/haskell)~~
1. ~~[Circumference Pathing](https://www.codewars.com/kata/54c26ee86fd2903443001394/haskell)~~
1. ~~[Collatz Conjecture Length](https://www.codewars.com/kata/54fb963d3fe32351f2000102/haskell)~~
1. ~~[Color Choice](https://www.codewars.com/kata/55be10de92aad5ef28000023/haskell)~~
1. ~~[Combinations](https://www.codewars.com/kata/54492291ec342c4a440008c5/haskell)~~
1. ~~[Binary Tree Search (not BST)](https://www.codewars.com/kata/5acc79efc6fde7838a0000a0/haskell)~~
1. ~~[Binary Tree Top Line](https://www.codewars.com/kata/5acf6061307eb22aff000162/haskell)~~
1. ~~[Bingo ( Or Not )](https://www.codewars.com/kata/5a1ee4dfffe75f0fcb000145/haskell)~~
1. ~~[Boiled Eggs](https://www.codewars.com/kata/52b5247074ea613a09000164/haskell)~~
1. ~~[Bowling score calculator](https://www.codewars.com/kata/5427db696f30afd74b0006a3/haskell)~~
1. ~~[Candy problem](https://www.codewars.com/kata/55466644b5d240d1d70000ba/haskell)~~
1. ~~[Common Bit Twiddles](https://www.codewars.com/kata/542332c8c2cf7ccbbb000005/haskell)~~
1. ~~[Common Denominators](https://www.codewars.com/kata/54d7660d2daf68c619000d95/haskell)~~
1. ~~[Common Substrings](https://www.codewars.com/kata/5669a5113c8ebf16ed00004c/haskell)~~
1. ~~[Compare powers](https://www.codewars.com/kata/55b2549a781b5336c0000103/haskell)~~
1. ~~[Compare Strings by Sum of Chars](https://www.codewars.com/kata/576bb3c4b1abc497ec000065/haskell)~~
1. ~~[Compare Versions](https://www.codewars.com/kata/53b138b3b987275b46000115/haskell)~~
1. ~~[Complete The Pattern #2](https://www.codewars.com/kata/55733d3ef7c43f8b0700007c/haskell)~~
1. ~~[Complete The Pattern #3 (Horizontal Image of #2)](https://www.codewars.com/kata/557341907fbf439911000022/haskell)~~
1. ~~[Complete The Pattern #4](https://www.codewars.com/kata/55736129f78b30311300010f/haskell)~~
1. ~~[CompoundArray](https://www.codewars.com/kata/56044de2aa75e28875000017/haskell)~~
1. ~~[Consecutive strings](https://www.codewars.com/kata/56a5d994ac971f1ac500003e/haskell)~~
1. ~~[Convert a linked list to a string](https://www.codewars.com/kata/582c297e56373f0426000098/haskell)~~
1. ~~[Cartesian neighbors](https://www.codewars.com/kata/58989a079c70093f3e00008d/haskell)~~
1. ~~[Concatenate two list](https://www.codewars.com/kata/56a2d27f8af7384815000037/haskell)~~
1. ~~[Constructing finite fields using binary polynoms](https://www.codewars.com/kata/54f1b7b3f58ba8ee720005a8/haskell)~~
1. ~~[Convert number to reversed array of digits](https://www.codewars.com/kata/5583090cbe83f4fd8c000051/haskell)~~
1. ~~[Convert string to camel case](https://www.codewars.com/kata/517abf86da9663f1d2000003/haskell)~~
1. ~~[Converting integer to currency format](https://www.codewars.com/kata/54e9554c92ad5650fe00022b/haskell)~~
1. ~~[Convexity of a polygon](https://www.codewars.com/kata/59d513169f0cbce39b0000c8/haskell)~~
1. ~~[Conway's Game of Life  - Unlimited Edition](https://www.codewars.com/kata/52423db9add6f6fc39000354/haskell)~~
1. ~~[Conway's Look and Say - Generalized](https://www.codewars.com/kata/530045e3c7c0f4d3420001af/haskell)~~
1. ~~[8-ball setup validation](https://www.codewars.com/kata/58fa711d9fd13e2da9000f8a/haskell)~~
1. ~~[ASCII85 Encoding & Decoding](https://www.codewars.com/kata/5277dc3ff4bfbd9a36000c1c/haskell)~~
1. ~~[Auto program generation](https://www.codewars.com/kata/5840bf7d6312ce9a2000017f/haskell)~~
1. ~~[Roman Numerals Decoder](https://www.codewars.com/kata/51b6249c4612257ac0000005/haskell)~~
1. ~~[Thinkful - List and Loop Drills: Lists of lists](https://www.codewars.com/kata/586e1d458cb711f0a800033b/haskell)~~
1. ~~[Thinkful - List Drills: Longest word](https://www.codewars.com/kata/58670300f04e7449290000e5/haskell)~~
1. ~~[Thinkful - Number Drills: Rømer temperature](https://www.codewars.com/kata/5862eeeae20244d5eb000005/haskell)~~
1. ~~[Thinkful - String Drills: Areacode extractor](https://www.codewars.com/kata/585a36b445376cbc22000072/haskell)~~
1. ~~[Thinkful - String Drills: Repeater](https://www.codewars.com/kata/585a1a227cb58d8d740001c3/haskell)~~