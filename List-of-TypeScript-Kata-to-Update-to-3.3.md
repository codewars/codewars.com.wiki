## Background

TypeScript 3.3 was added and it's not fully compatible with 2.4 on Codewars because we've decided to use `--strict` and avoid concatenation.

After running a script to automatically update existing kata, we found that most of them contains implicit `any` in reference solutions or test helpers. Also, many of them doesn't follow best practices (e.g., unnecessary class with static method is exported).

## How to Enable 3.3

To enable `3.3`, the errors need to be fixed by editing kata. See [Privileges](https://github.com/Codewars/codewars.com/wiki/Privileges) for what you need to be able to edit kata.
For most errors, solutions shouldn't be invalidated if it's written properly.

If a kata uses preloaded code, it needs to be imported explicitly (`import { foo } from "./preloaded"`) to enable `3.3`. This might invalidate solutions depending on the usage.

Also, consider fixing unidiomatic TypeScript:
- Using static methods in unnecessary class instead of simple function.
- Extending prototypes of builtins

## List of Kata

The following kata needs to be updated. Any help will be appreciated.

1. [Check and Mate?](https://www.codewars.com/kata/52fcc820f7214727bc0004b7/typescript)
1. [Coordinates Validator](https://www.codewars.com/kata/5269452810342858ec000951/typescript)
1. [Correct the time-string](https://www.codewars.com/kata/57873ab5e55533a2890000c7/typescript)
1. [Count of positives / sum of negatives](https://www.codewars.com/kata/576bb71bbbcf0951d5000044/typescript)
1. [Count the Digit](https://www.codewars.com/kata/566fc12495810954b1000030/typescript)
1. [Count the smiley faces!](https://www.codewars.com/kata/583203e6eb35d7980400002a/typescript)
1. [Counting power sets](https://www.codewars.com/kata/54381f0b6f032f933c000108/typescript)
1. [Counting sheep...](https://www.codewars.com/kata/54edbc7200b811e956000556/typescript)
1. [Credit card issuer checking](https://www.codewars.com/kata/5701e43f86306a615c001868/typescript)
1. [Dashatize it](https://www.codewars.com/kata/58223370aef9fc03fd000071/typescript)
1. [Dead Ants](https://www.codewars.com/kata/57d5e850bfcdc545870000b7/typescript)
1. [Decimal to Factorial and Back](https://www.codewars.com/kata/54e320dcebe1e583250008fd/typescript)
1. [Decipher this! ](https://www.codewars.com/kata/581e014b55f2c52bb00000f8/typescript)
1. [Decode the Morse code ](https://www.codewars.com/kata/54b724efac3d5402db00065e/typescript)
1. [Decode the Morse code, advanced](https://www.codewars.com/kata/54b72c16cd7f5154e9000457/typescript)
1. [Descending Order](https://www.codewars.com/kata/5467e4d82edf8bbf40000155/typescript)
1. [Devil's Sequence](https://www.codewars.com/kata/582110dc2fd420bf7f00117b/typescript)
1. [DevOps legacy roasting ->  disco inferno -> burn baby burn](https://www.codewars.com/kata/58ade79f3c97367977000274/typescript)
1. [DevOps New Kids On The Block VS Homie The  Clown](https://www.codewars.com/kata/58b497914c5d0af407000049/typescript)
1. [Digital cypher](https://www.codewars.com/kata/592e830e043b99888600002d/typescript)
1. [Digital cypher vol 2](https://www.codewars.com/kata/592edfda5be407b9640000b2/typescript)
1. [Disemvowel Trolls](https://www.codewars.com/kata/52fba66badcd10859f00097e/typescript)
1. [DNA to RNA Conversion](https://www.codewars.com/kata/5556282156230d0e5e000089/typescript)
1. [Do I get a bonus?](https://www.codewars.com/kata/56f6ad906b88de513f000d96/typescript)
1. [Do you know how to make Query String?](https://www.codewars.com/kata/595249fc10b69f4f7a000003/typescript)
1. [Domino Reaction](https://www.codewars.com/kata/584cfac5bd160694640000ae/typescript)
1. [Don't give me five!](https://www.codewars.com/kata/5813d19765d81c592200001a/typescript)
1. [Driving Licence](https://www.codewars.com/kata/586a1af1c66d18ad81000134/typescript)
1. [Ease the StockBroker](https://www.codewars.com/kata/54de3257f565801d96001200/typescript)
1. [Easy Cyclist's Training](https://www.codewars.com/kata/5879f95892074d769f000272/typescript)
1. [Equalize the array!](https://www.codewars.com/kata/580a1a4af195dbc9ed00006c/typescript)
1. [Esolang Interpreters #1 - Introduction to Esolangs and My First Interpreter (MiniStringFuck)](https://www.codewars.com/kata/586dd26a69b6fd46dd0000c0/typescript)
1. [Esolang Interpreters #2 - Custom Smallfuck Interpreter](https://www.codewars.com/kata/58678d29dbca9a68d80000d7/typescript)
1. [Esolang Interpreters #3 - Custom Paintf**k Interpreter](https://www.codewars.com/kata/5868a68ba44cfc763e00008d/typescript)
1. [Esolang Interpreters #4 - Boolfuck Interpreter](https://www.codewars.com/kata/5861487fdb20cff3ab000030/typescript)
1. [Euler's method for a first-order ODE](https://www.codewars.com/kata/56347fcfd086de8f11000014/typescript)
1. [Evaluate mathematical expression](https://www.codewars.com/kata/52a78825cdfc2cfc87000005/typescript)
1. [Even numbers in an array](https://www.codewars.com/kata/5a431c0de1ce0ec33a00000c/typescript)
1. [Even or Odd](https://www.codewars.com/kata/53da3dbb4a5168369a0000fe/typescript)
1. [Evens and Odds](https://www.codewars.com/kata/583ade15666df5a64e000058/typescript)
1. [Exclusive "or" (xor) Logical Operator](https://www.codewars.com/kata/56fa3c5ce4d45d2a52001b3c/typescript)
1. [Exes and Ohs](https://www.codewars.com/kata/55908aad6620c066bc00002a/typescript)
1. [Factorial tail](https://www.codewars.com/kata/55c4eb777e07c13528000021/typescript)
1. [Fake Binary](https://www.codewars.com/kata/57eae65a4321032ce000002d/typescript)
1. [Fibo akin](https://www.codewars.com/kata/5772382d509c65de7e000982/typescript)
1. [File Path Operations](https://www.codewars.com/kata/5844e0890d3bedc5c5000e54/typescript)
1. [Financing Plan on Planet XY140Z-n](https://www.codewars.com/kata/559ce00b70041bc7b600013d/typescript)
1. [First Variation on Caesar Cipher](https://www.codewars.com/kata/5508249a98b3234f420000fb/typescript)
1. [Floating-point Approximation (I)](https://www.codewars.com/kata/58184387d14fc32f2b0012b2/typescript)
1. [Floating-point Approximation (II)](https://www.codewars.com/kata/581ee0db1bbdd04e010002fd/typescript)
1. [Fold an array](https://www.codewars.com/kata/57ea70aa5500adfe8a000110/typescript)
1. [Form The Largest ](https://www.codewars.com/kata/5a4ea304b3bfa89a9900008e/typescript)
1. [Form The Minimum](https://www.codewars.com/kata/5ac6932b2f317b96980000ca/typescript)
1. [Framed Reflection](https://www.codewars.com/kata/581331293788bc1702001fa6/typescript)
1. [Frequency sequence](https://www.codewars.com/kata/585a033e3a36cdc50a00011c/typescript)
1. [Fruit Machine](https://www.codewars.com/kata/590adadea658017d90000039/typescript)
1. [Function 3 - multiplying two numbers](https://www.codewars.com/kata/523b66342d0c301ae400003b/typescript)
1. [Functional SQL](https://www.codewars.com/kata/545434090294935e7d0010ab/typescript)
1. [Functions of Integers on Cartesian Plane](https://www.codewars.com/kata/559e3224324a2b6e66000046/typescript)
1. [GA-DE-RY-PO-LU-KI cypher](https://www.codewars.com/kata/592a6ad46d6c5a62b600003f/typescript)
1. [Gap in Primes](https://www.codewars.com/kata/561e9c843a2ef5a40c0000a4/typescript)
1. [Gematria for all](https://www.codewars.com/kata/573c91c5eaffa3bd350000b0/typescript)
1. [Get the mean of an array](https://www.codewars.com/kata/563e320cee5dddcf77000158/typescript)
1. [Get the Middle Character](https://www.codewars.com/kata/56747fd5cb988479af000028/typescript)
1. [Getting along with Integer Partitions](https://www.codewars.com/kata/55cf3b567fc0e02b0b00000b/typescript)
1. [Going to the cinema](https://www.codewars.com/kata/562f91ff6a8b77dfe900006e/typescript)
1. [Going to zero or to infinity?](https://www.codewars.com/kata/55a29405bc7d2efaff00007c/typescript)
1. [Grasshopper - Messi goals function](https://www.codewars.com/kata/55f73be6e12baaa5900000d4/typescript)
1. [Grasshopper - Summation](https://www.codewars.com/kata/55d24f55d7dd296eb9000030/typescript)
1. [Growth of a Population](https://www.codewars.com/kata/563b662a59afc2b5120000c6/typescript)
1. [Head, Tail, Init and Last](https://www.codewars.com/kata/54592a5052756d5c5d0009c3/typescript)
1. [Hëävÿ Mëtäl Ümläüts](https://www.codewars.com/kata/57d4e99bec16701a67000033/typescript)
1. [Help Kiyo きよ solve her problems LCM Fun!](https://www.codewars.com/kata/5872bb7faa04282110000124/typescript)
1. [Help Suzuki complete his chores!](https://www.codewars.com/kata/584dc1b7766c2bb158000226/typescript)
1. [Help Suzuki count his vegetables....](https://www.codewars.com/kata/56ff1667cc08cacf4b00171b/typescript)
1. [Help Suzuki rake his garden!](https://www.codewars.com/kata/571c1e847beb0a8f8900153d/typescript)
1. [Help the bookseller !](https://www.codewars.com/kata/54dc6f5a224c26032800005c/typescript)
1. [Help your granny!](https://www.codewars.com/kata/5536a85b6ed4ee5a78000035/typescript)
1. [Hero's root](https://www.codewars.com/kata/55efecb8680f47654c000095/typescript)
1. [Hex Hash Sum](https://www.codewars.com/kata/5ab363ff6a176b29880000dd/typescript)
1. [Hex to Decimal](https://www.codewars.com/kata/57a4d500e298a7952100035d/typescript)
1. [Hidden "Cubic" numbers](https://www.codewars.com/kata/55031bba8cba40ada90011c4/typescript)
1. [Highest and Lowest](https://www.codewars.com/kata/554b4ac871d6813a03000035/typescript)
1. [Hollow array](https://www.codewars.com/kata/59b72376460387017e000062/typescript)
1. [How Green Is My Valley?](https://www.codewars.com/kata/56e3cd1d93c3d940e50006a4/typescript)
1. [How many stairs will Suzuki climb in 20 years?](https://www.codewars.com/kata/56fc55cd1f5a93d68a001d4e/typescript)
1. [How Much?](https://www.codewars.com/kata/55b4d87a3766d9873a0000d4/typescript)
1. [If you can't sleep, just count sheep!!](https://www.codewars.com/kata/5b077ebdaf15be5c7f000077/typescript)
1. [Integers: Recreation One](https://www.codewars.com/kata/55aa075506463dac6600010d/typescript)
1. [Integers: Recreation Two](https://www.codewars.com/kata/55e86e212fce2aae75000060/typescript)
1. [IQ Test](https://www.codewars.com/kata/552c028c030765286c00007d/typescript)
1. [Irreducible Sum of Rationals](https://www.codewars.com/kata/5517fcb0236c8826940003c9/typescript)
1. [Is  my friend cheating?](https://www.codewars.com/kata/5547cc7dcad755e480000004/typescript)
1. [Is Array?](https://www.codewars.com/kata/5728fd7ea1f69f234c00000a/typescript)
1. [Is integer safe to use?](https://www.codewars.com/kata/55a4f9afeffe4231090000d6/typescript)
1. [Is It Negative Zero (-0)?](https://www.codewars.com/kata/5c5086287bc6600001c7589a/typescript)
1. [isReallyNaN](https://www.codewars.com/kata/56c24c58e0c0f741d4001aef/typescript)
1. [Jaden Casing Strings](https://www.codewars.com/kata/5390bac347d09b7da40006f6/typescript)
1. [Jenny's secret message](https://www.codewars.com/kata/55225023e1be1ec8bc000390/typescript)
1. [John and Ann sign up for Codewars](https://www.codewars.com/kata/57591ef494aba64d14000526/typescript)
1. [k-Primes](https://www.codewars.com/kata/5726f813c8dcebf5ed000a6b/typescript)
1. [Killer Garage Door](https://www.codewars.com/kata/58b1ae711fcffa34090000ea/typescript)
1. [L1: Bartender, drinks!](https://www.codewars.com/kata/568dc014440f03b13900001d/typescript)
1. [Largest integer exponent](https://www.codewars.com/kata/59b139d69c56e8939700009d/typescript)
1. [Length of missing array](https://www.codewars.com/kata/57b6f5aadb5b3d0ae3000611/typescript)
1. [Looking for a benefactor](https://www.codewars.com/kata/569b5cec755dd3534d00000f/typescript)
1. [Magnet particules in boxes](https://www.codewars.com/kata/56c04261c3fcf33f2d000534/typescript)
1. [Matrix Determinant](https://www.codewars.com/kata/52a382ee44408cea2500074c/typescript)
1. [Maximum Length Difference](https://www.codewars.com/kata/5663f5305102699bad000056/typescript)
1. [Median fun fun](https://www.codewars.com/kata/582609930626631a9600003e/typescript)
1. [Mexican Wave](https://www.codewars.com/kata/58f5c63f1e26ecda7e000029/typescript)
1. [Min Factor Distance](https://www.codewars.com/kata/59b8614a5227dd64dc000008/typescript)
1. [Mirror object - tcejbo rorriM](https://www.codewars.com/kata/586305e8916e244b66001a93/typescript)
1. [MOD 256 without the MOD operator](https://www.codewars.com/kata/581e1d083a4820eb4f00004f/typescript)
1. [Moduli number system](https://www.codewars.com/kata/54db15b003e88a6a480000b9/typescript)
1. [Molecule to atoms](https://www.codewars.com/kata/52f831fa9d332c6591000511/typescript)
1. [Most digits](https://www.codewars.com/kata/58daa7617332e59593000006/typescript)
1. [Multiples of 3 or 5](https://www.codewars.com/kata/514b92a657cdc65150000006/typescript)
1. [Mutual Recursion](https://www.codewars.com/kata/53a1eac7e0afd3ad3300008b/typescript)
1. [My smallest code interpreter (aka Brainf**k)](https://www.codewars.com/kata/526156943dfe7ce06200063e/typescript)
1. [New £5 notes collectors!](https://www.codewars.com/kata/58029cc9af749f80e3001e34/typescript)
1. [Nice Array](https://www.codewars.com/kata/59b844528bcb7735560000a0/typescript)
1. [Ninja vs Samurai: Strike](https://www.codewars.com/kata/517b0f33cd023d848d000001/typescript)
1. [Number of Divisions](https://www.codewars.com/kata/5913152be0b295cf99000001/typescript)
1. [Number of People in the Bus](https://www.codewars.com/kata/5648b12ce68d9daa6b000099/typescript)
1. [Numbers with this digit inside](https://www.codewars.com/kata/57ad85bb7cb1f3ae7c000039/typescript)
1. [Odd-Even String Sort](https://www.codewars.com/kata/580755730b5a77650500010c/typescript)
1. [Pagination control - Showing page numbers](https://www.codewars.com/kata/57a7cb5f53ba3350c60000e7/typescript)
1. [Parabolic Arc Length](https://www.codewars.com/kata/562e274ceca15ca6e70000d3/typescript)
1. [Parse float](https://www.codewars.com/kata/57a386117cb1f31890000039/typescript)
1. [Parse nice int from char problem](https://www.codewars.com/kata/557cd6882bfa3c8a9f0000c1/typescript)
1. [Parts of a list](https://www.codewars.com/kata/56f3a1e899b386da78000732/typescript)
1. [Perimeter of a Rectangle](https://www.codewars.com/kata/58424c2e5692f50715000080/typescript)
1. [Perimeter of squares in a rectangle](https://www.codewars.com/kata/559a28007caad2ac4e000083/typescript)
1. [Phone Directory](https://www.codewars.com/kata/56baeae7022c16dd7400086e/typescript)
1. [PI approximation ](https://www.codewars.com/kata/550527b108b86f700000073f/typescript)
1. [Pie Chart](https://www.codewars.com/kata/59006675bb1fb31ae400012b/typescript)
1. [Pigs in a Pen](https://www.codewars.com/kata/58fdcc51b4f81a0b1e00003e/typescript)
1. [Ping Pong](https://www.codewars.com/kata/585aad11f59b3c25500001d4/typescript)
1. [Playing on a chessboard](https://www.codewars.com/kata/55ab4f980f2d576c070000f4/typescript)
1. [Playing with cubes II](https://www.codewars.com/kata/55c0ac142326fdf18d0000af/typescript)
1. [Playing with passphrases](https://www.codewars.com/kata/559536379512a64472000053/typescript)
1. [Plural](https://www.codewars.com/kata/52ceafd1f235ce81aa00073a/typescript)
1. [Pong! [Basics]](https://www.codewars.com/kata/5b432bdf82417e3f39000195/typescript)
1. [Possiblities Array](https://www.codewars.com/kata/59b710ed70a3b7dd8f000027/typescript)
1. [Potion Class 101](https://www.codewars.com/kata/5981ff1daf72e8747d000091/typescript)
1. [Power of two](https://www.codewars.com/kata/534d0a229345375d520006a0/typescript)
1. [Predict your age!](https://www.codewars.com/kata/5aff237c578a14752d0035ae/typescript)
1. [Primes in numbers](https://www.codewars.com/kata/54d512e62a5e54c96200019e/typescript)
1. [Printer Errors](https://www.codewars.com/kata/56541980fa08ab47a0000040/typescript)
1. [Printing Array elements with Comma delimiters](https://www.codewars.com/kata/56e2f59fb2ed128081001328/typescript)
1. [Prize Draw](https://www.codewars.com/kata/5616868c81a0f281e500005c/typescript)
1. [Product of consecutive Fib numbers](https://www.codewars.com/kata/5541f58a944b85ce6d00006a/typescript)
1. [Projectile Motion](https://www.codewars.com/kata/5af96cea3e9715ec670001dd/typescript)
1. [Pure Functions](https://www.codewars.com/kata/59bdbe9d46038724ca0000b9/typescript)
1. [Rainfall](https://www.codewars.com/kata/56a32dd6e4f4748cc3000006/typescript)
1. [Rectangle into Squares](https://www.codewars.com/kata/55466989aeecab5aac00003e/typescript)
1. [Recursion #1 - Factorial](https://www.codewars.com/kata/5694cb0ec554589633000036/typescript)
1. [Reducing by rules to get the result](https://www.codewars.com/kata/585ba6dff59b3cef3f000132/typescript)
1. [Reducing by steps](https://www.codewars.com/kata/56efab15740d301ab40002ee/typescript)
1. [Regexp Basics - is it a digit?](https://www.codewars.com/kata/567bf4f7ee34510f69000032/typescript)
1. [Regular expression for binary numbers divisible by 5](https://www.codewars.com/kata/5647c3858d4acbbe550000ad/typescript)
1. [Remove duplicate words](https://www.codewars.com/kata/5b39e3772ae7545f650000fc/typescript)
1. [Remove First and Last Character](https://www.codewars.com/kata/56bc28ad5bdaeb48760009b0/typescript)
1. [Remove String Spaces](https://www.codewars.com/kata/57eae20f5500ad98e50002c5/typescript)
1. [Replace every nth](https://www.codewars.com/kata/57fcaed83206fb15fd00027a/typescript)
1. [Replace vowels](https://www.codewars.com/kata/5835e18aae05334410000032/typescript)
1. [Return Negative](https://www.codewars.com/kata/55685cd7ad70877c23000102/typescript)
1. [Return the closest number multiple of 10](https://www.codewars.com/kata/58249d08b81f70a2fc0001a4/typescript)
1. [Reverse or rotate?](https://www.codewars.com/kata/56b5afb4ed1f6d5fb0000991/typescript)
1. [Reversed sequence ](https://www.codewars.com/kata/5a00e05cc374cb34d100000d/typescript)
1. [Roman Numerals Decoder](https://www.codewars.com/kata/51b6249c4612257ac0000005/typescript)
1. [Roman Numerals Encoder](https://www.codewars.com/kata/51b62bf6a9c58071c600001b/typescript)
1. [Rotate a square matrix like a vortex](https://www.codewars.com/kata/58d3cf477a4ea9bb2f000103/typescript)
1. [Rotate for a Max](https://www.codewars.com/kata/56a4872cbb65f3a610000026/typescript)
1. [Route Calculator](https://www.codewars.com/kata/581bc0629ad9ff9873000316/typescript)
1. [Safen User Input Part I - htmlspecialchars](https://www.codewars.com/kata/56bcaedfcf6b7f2125001118/typescript)
1. [Salesman's Travel](https://www.codewars.com/kata/56af1a20509ce5b9b000001e/typescript)
1. [Save Mark Watney- The Martian!](https://www.codewars.com/kata/57fcadd2334ad3bbbc00023c/typescript)
1. [Scaling Squared Strings](https://www.codewars.com/kata/56ed20a2c4e5d69155000301/typescript)
1. [Second Variation on Caesar Cipher](https://www.codewars.com/kata/55084d3898b323f0aa000546/typescript)
1. [Short Long Short](https://www.codewars.com/kata/50654ddff44f800200000007/typescript)
1. [Shortest Word](https://www.codewars.com/kata/57cebe1dc6fdc20c57000ac9/typescript)
1. [Simple beads count](https://www.codewars.com/kata/58712dfa5c538b6fc7000569/typescript)
1. [Simple Fun #23: Square Digits Sequence](https://www.codewars.com/kata/5886d65e427c27afeb0000c1/typescript)
1. [Simple Fun #87: Shuffled Array](https://www.codewars.com/kata/589573e3f0902e8919000109/typescript)
1. [Simple Fun #88: Sort By Height](https://www.codewars.com/kata/589577f0d1b93ae32a000001/typescript)
1. [Simplify Compound Fractions](https://www.codewars.com/kata/534161c506654f1559000483/typescript)
1. [Simpson's Rule - Approximate Integration](https://www.codewars.com/kata/565abd876ed46506d600000d/typescript)
1. [Smoking Timmy](https://www.codewars.com/kata/5a0aae48ba2a14cfa600016d/typescript)
1. [Some Egyptian fractions](https://www.codewars.com/kata/54f8693ea58bce689100065f/typescript)
1. [Sort an array by value and index](https://www.codewars.com/kata/58e0cb3634a3027180000040/typescript)
1. [Sort Numbers](https://www.codewars.com/kata/5174a4c0f2769dd8b1000003/typescript)
1. [Sort the columns of a csv-file](https://www.codewars.com/kata/57f7f71a7b992e699400013f/typescript)
1. [Sorted? yes? no? how?](https://www.codewars.com/kata/580a4734d6df748060000045/typescript)
1. [Sorting on planet Twisted-3-7](https://www.codewars.com/kata/58068479c27998b11900056e/typescript)
1. [Speed Control](https://www.codewars.com/kata/56484848ba95170a8000004d/typescript)
1. [Split all even numbers to odd ones in different ways](https://www.codewars.com/kata/5883b79101b769456e000003/typescript)
1. [Split The Bill](https://www.codewars.com/kata/5641275f07335295f10000d0/typescript)
1. [Square Every Digit](https://www.codewars.com/kata/546e2562b03326a88e000020/typescript)
1. [Square into Squares. Protect trees!](https://www.codewars.com/kata/54eb33e5bc1a25440d000891/typescript)
1. [Srot the inner ctonnet in dsnnieedcg oredr](https://www.codewars.com/kata/5898b4b71d298e51b600014b/typescript)
1. [Statistics for an Athletic Association](https://www.codewars.com/kata/55b3425df71c1201a800009c/typescript)
1. [Steps in k-primes](https://www.codewars.com/kata/5a48948e145c46820b00002f/typescript)
1. [Steps in Primes](https://www.codewars.com/kata/5613d06cee1e7da6d5000055/typescript)
1. [Stop gninnipS My sdroW!](https://www.codewars.com/kata/5264d2b162488dc400000001/typescript)
1. [Street Fighter 2 - Character Selection](https://www.codewars.com/kata/5853213063adbd1b9b0000be/typescript)
1. [Street Fighter 2 - Character Selection - Part 2](https://www.codewars.com/kata/58583922c1d5b415b00000ff/typescript)
1. [String ends with?](https://www.codewars.com/kata/51f2d1cafc9c0f745c00037d/typescript)
1. [String Pyramid](https://www.codewars.com/kata/5797d1a9c38ec2de1f00017b/typescript)
1. [String repeat](https://www.codewars.com/kata/57a0e5c372292dd76d000d7e/typescript)
1. [String Templates - Bug Fixing #5](https://www.codewars.com/kata/55c90cad4b0fe31a7200001f/typescript)
1. [Strings Mix](https://www.codewars.com/kata/5629db57620258aa9d000014/typescript)
1. [STRONGN  Strong Number (Special Numbers Series #2)  ](https://www.codewars.com/kata/5a4d303f880385399b000001/typescript)
1. [Sum by Factors](https://www.codewars.com/kata/54d496788776e49e6b00052f/typescript)
1. [Sum of positive](https://www.codewars.com/kata/5715eaedb436cf5606000381/typescript)
1. [Sum of the first nth term of Series](https://www.codewars.com/kata/555eded1ad94b00403000071/typescript)
1. [Sum of Triangular Numbers](https://www.codewars.com/kata/580878d5d27b84b64c000b51/typescript)
1. [Sum without highest and lowest number](https://www.codewars.com/kata/576b93db1129fcf2200001e6/typescript)
1. [Switch it Up!](https://www.codewars.com/kata/5808dcb8f0ed42ae34000031/typescript)
1. [Tank Truck](https://www.codewars.com/kata/55f3da49e83ca1ddae0000ad/typescript)
1. [Target Date](https://www.codewars.com/kata/569218bc919ccba77000000b/typescript)
1. [The 12 Days of Christmas](https://www.codewars.com/kata/57dd3a06eb0537b899000a64/typescript)
1. [The Book of Mormon](https://www.codewars.com/kata/58373ba351e3b615de0001c3/typescript)
1. [The Coupon Code](https://www.codewars.com/kata/539de388a540db7fec000642/typescript)
1. [The Feast of Many Beasts](https://www.codewars.com/kata/5aa736a455f906981800360d/typescript)
1. [The Rhinestone Cowboy  ~ Count the dollars in his boots!](https://www.codewars.com/kata/58a2a561f749ed763c00000b/typescript)
1. [The search for Primes! Twin Primes!](https://www.codewars.com/kata/596549c7743cf369b900021b/typescript)
1. [Thinkful - String Drills: Repeater](https://www.codewars.com/kata/585a1a227cb58d8d740001c3/typescript)
1. [Third Angle of a Triangle](https://www.codewars.com/kata/5a023c426975981341000014/typescript)
1. [To square(root) or not to square(root)](https://www.codewars.com/kata/57f6ad55cca6e045d2000627/typescript)
1. [Tortoise racing](https://www.codewars.com/kata/55e2adece53b4cdcb900006c/typescript)
1. [Transpose two strings in an array](https://www.codewars.com/kata/581f4ac139dc423f04000b99/typescript)
1. [Truthy and Falsy](https://www.codewars.com/kata/595c2988d946a13298000157/typescript)
1. [Turn the Mars rover to take pictures](https://www.codewars.com/kata/588e68aed4cff457d300002e/typescript)
1. [Twice linear](https://www.codewars.com/kata/5672682212c8ecf83e000050/typescript)
1. [Two Oldest Ages](https://www.codewars.com/kata/511f11d355fe575d2c000001/typescript)
1. [Two to One](https://www.codewars.com/kata/5656b6906de340bd1b0000ac/typescript)
1. [Unflatten a list (Easy)](https://www.codewars.com/kata/57e2dd0bec7d247e5600013a/typescript)
1. [Unflatten a list (Harder than easy)](https://www.codewars.com/kata/57e5aa1d7fbcc988800001ae/typescript)
1. [up AND down](https://www.codewars.com/kata/56cac350145912e68b0006f0/typescript)
1. [Upstream/Downstream](https://www.codewars.com/kata/58162692c2a518f03a000189/typescript)
1. [Valid Braces](https://www.codewars.com/kata/5277c8a221e209d3f6000b56/typescript)
1. [Vowel Count](https://www.codewars.com/kata/54ff3102c1bad923760001f3/typescript)
1. [Vowel Shifting](https://www.codewars.com/kata/577e277c9fb2a5511c00001d/typescript)
1. [We are the Robots d[(0)(0)]b](https://www.codewars.com/kata/587ae98e2ab0ef32ef00004c/typescript)
1. [Wealth equality, finally!](https://www.codewars.com/kata/5815f7e789063238b30001aa/typescript)
1. [Weight for weight](https://www.codewars.com/kata/55c6126177c9441a570000cc/typescript)
1. [Weird prime generator](https://www.codewars.com/kata/562b384167350ac93b00010c/typescript)
1. [What doesn't belong to these?](https://www.codewars.com/kata/583dee7395a0632356000a0f/typescript)
1. [What's your running pace?](https://www.codewars.com/kata/578b8c0e84ac69a4d20004c8/typescript)
1. [Which are  in?](https://www.codewars.com/kata/550554fd08b86f84fe000a58/typescript)
1. [Whitespace Interpreter](https://www.codewars.com/kata/52dc4688eca89d0f820004c6/typescript)
1. [Will you make it?](https://www.codewars.com/kata/5861d28f124b35723e00005e/typescript)
1. [You're a square!](https://www.codewars.com/kata/54c27a33fb7da0db0100040e/typescript)
1. [Your order,  please](https://www.codewars.com/kata/55c45be3b2079eccff00010f/typescript)


## Updated

1. ~~[1/n- Cycle](https://www.codewars.com/kata/5a057ec846d843c81a0000ad/typescript)~~
1. ~~[A Chain adding function](https://www.codewars.com/kata/539a0e4d85e3425cb0000a88/typescript)~~
1. ~~[A Needle in the Haystack](https://www.codewars.com/kata/56676e8fabd2d1ff3000000c/typescript)~~
1. ~~[A Rule of Divisibility by 13](https://www.codewars.com/kata/564057bc348c7200bd0000ff/typescript)~~
1. ~~[A Rule of Divisibility by 7](https://www.codewars.com/kata/55e6f5e58f7817808e00002e/typescript)~~
1. ~~[A Simple Music Decoder](https://www.codewars.com/kata/58de42bab4b74c214d0000e2/typescript)~~
1. ~~[A Simple Music Encoder](https://www.codewars.com/kata/58db9545facc51e3db00000a/typescript)~~
1. ~~[A disguised sequence (I)](https://www.codewars.com/kata/563f0c54a22b9345bf000053/typescript)~~
1. ~~[AD2070: Help Lorimar troubleshoot his robots-  ultrasonic distance analysis](https://www.codewars.com/kata/57102bbfd860a3369300089c/typescript)~~
1. ~~[AD2070:Help Lorimar troubleshoot his robots-Search and Disable](https://www.codewars.com/kata/57dc0ffed8f92982af0000f6/typescript)~~
1. ~~[ASCII Fighter Jet HUD](https://www.codewars.com/kata/5aba671b95e0218212000020/typescript)~~
1. ~~[ASCII85 Encoding & Decoding](https://www.codewars.com/kata/5277dc3ff4bfbd9a36000c1c/typescript)~~
1. ~~[Abbreviate a Two Word Name](https://www.codewars.com/kata/57eadb7ecd143f4c9c0000a3/typescript)~~
1. ~~[Adding values of arrays in a shifted way](https://www.codewars.com/kata/57c7231c484cf9e6ac000090/typescript)~~
1. ~~[All Inclusive?](https://www.codewars.com/kata/5700c9acc1555755be00027e/typescript)~~
1. ~~[Anchorize me! ](https://www.codewars.com/kata/5722aeda785220c84900109b/typescript)~~
1. ~~[Are they the "same"?](https://www.codewars.com/kata/550498447451fbbd7600041c/typescript)~~
1. ~~[Arguments to Binary addition](https://www.codewars.com/kata/57642a90dee2da8dd3000161/typescript)~~
1. ~~[Authenticate a list of usernames](https://www.codewars.com/kata/5819ba1e73b986d4160004f7/typescript)~~
1. ~~[Average Scores](https://www.codewars.com/kata/57b68bc7b69bfc8209000307/typescript)~~
1. ~~[Averages of numbers](https://www.codewars.com/kata/57d2807295497e652b000139/typescript)~~
1. ~~[BASIC: Making Six Toast.](https://www.codewars.com/kata/5834fec22fb0ba7d080000e8/typescript)~~
1. ~~[Backwards Read Primes](https://www.codewars.com/kata/5539fecef69c483c5a000015/typescript)~~
1. ~~[Ball Upwards](https://www.codewars.com/kata/566be96bb3174e155300001b/typescript)~~
1. ~~[Banker's Plan](https://www.codewars.com/kata/56445c4755d0e45b8c00010a/typescript)~~
1. ~~[Base64 Encoding](https://www.codewars.com/kata/5270f22f862516c686000161/typescript)~~
1. ~~[Basic Mathematical Operations](https://www.codewars.com/kata/57356c55867b9b7a60000bd7/typescript)~~
1. ~~[Basic Training: Add item to an Array](https://www.codewars.com/kata/511f0fe64ae8683297000001/typescript)~~
1. ~~[Basic subclasses - Adam and Eve](https://www.codewars.com/kata/547274e24481cfc469000416/typescript)~~
1. ~~[Beginner Series #3 Sum of Numbers](https://www.codewars.com/kata/55f2b110f61eb01779000053/typescript)~~
1. ~~[Best travel](https://www.codewars.com/kata/55e7280b40e1c4a06d0000aa/typescript)~~
1. ~~[Binary Genetic Algorithms](https://www.codewars.com/kata/526f35b9c103314662000007/typescript)~~
1. ~~[Bleatrix Trotter (The Counting Sheep)](https://www.codewars.com/kata/59245b3c794d54b06600002a/typescript)~~
1. ~~[Bouncing Balls](https://www.codewars.com/kata/5544c7a5cb454edb3c000047/typescript)~~
1. ~~[Braking well](https://www.codewars.com/kata/565c0fa6e3a7d39dee000125/typescript)~~
1. ~~[Build a pile of Cubes](https://www.codewars.com/kata/5592e3bd57b64d00f3000047/typescript)~~
1. ~~[Build a square](https://www.codewars.com/kata/59a96d71dbe3b06c0200009c/typescript)~~
1. ~~[Bundesliga 1. Spieltag - First Match Day](https://www.codewars.com/kata/57c178e16662d0d932000120/typescript)~~
1. ~~[Buying a car](https://www.codewars.com/kata/554a44516729e4d80b000012/typescript)~~
1. ~~[Calculate BMI](https://www.codewars.com/kata/57a429e253ba3381850000fb/typescript)~~
1. ~~[Calculate average ](https://www.codewars.com/kata/57a2013acf1fa5bfc4000921/typescript)~~
1. ~~[Calculate mean and concatenate string](https://www.codewars.com/kata/56f7493f5d7c12d1690000b6/typescript)~~
1. ~~[Calculate the area of a regular n sides polygon inside a circle of radius r](https://www.codewars.com/kata/5a58ca28e626c55ae000018a/typescript)~~
1. ~~[CamelCase Method](https://www.codewars.com/kata/587731fda577b3d1b0001196/typescript)~~
1. ~~[Car Park Escape](https://www.codewars.com/kata/591eab1d192fe0435e000014/typescript)~~
1. ~~[Cartesian neighbors distance](https://www.codewars.com/kata/59cd39a7a25c8c117d00020c/typescript)~~
1. ~~[Cartesian neighbors](https://www.codewars.com/kata/58989a079c70093f3e00008d/typescript)~~
1. ~~[Catching Car Mileage Numbers](https://www.codewars.com/kata/52c4dd683bfd3b434c000292/typescript)~~
1. ~~[Century From Year](https://www.codewars.com/kata/5a3fe3dde1ce0e8ed6000097/typescript)~~
1. ~~[Ch4113ng3](https://www.codewars.com/kata/59e9f404fc3c49ab24000112/typescript)~~
1. ~~[Closest and Smallest](https://www.codewars.com/kata/5868b2de442e3fb2bb000119/typescript)~~
1. ~~[Coding with Squared Strings](https://www.codewars.com/kata/56fcc393c5957c666900024d/typescript)~~
1. ~~[Collatz Conjecture Length](https://www.codewars.com/kata/54fb963d3fe32351f2000102/typescript)~~
1. ~~[Collision Detection](https://www.codewars.com/kata/599da159a30addffd00000af/typescript)~~
1. ~~[Color Choice](https://www.codewars.com/kata/55be10de92aad5ef28000023/typescript)~~
1. ~~[Common Denominators](https://www.codewars.com/kata/54d7660d2daf68c619000d95/typescript)~~
1. ~~[Compare Strings by Sum of Chars](https://www.codewars.com/kata/576bb3c4b1abc497ec000065/typescript)~~
1. ~~[Complementary DNA](https://www.codewars.com/kata/554e4a2f232cdd87d9000038/typescript)~~
1. ~~[Composing squared strings](https://www.codewars.com/kata/56f253dd75e340ff670002ac/typescript)~~
1. ~~[Consecutive k-Primes](https://www.codewars.com/kata/573182c405d14db0da00064e/typescript)~~
1. ~~[Consecutive strings](https://www.codewars.com/kata/56a5d994ac971f1ac500003e/typescript)~~
1. ~~[Convert a Number to a String!](https://www.codewars.com/kata/5265326f5fda8eb1160004c8/typescript)~~
1. ~~[Convert a string to an array](https://www.codewars.com/kata/57e76bc428d6fbc2d500036d/typescript)~~
1. ~~[Convert boolean values to strings 'Yes' or 'No'.](https://www.codewars.com/kata/53369039d7ab3ac506000467/typescript)~~
1. ~~[Convert number to reversed array of digits](https://www.codewars.com/kata/5583090cbe83f4fd8c000051/typescript)~~
1. ~~[Deodorant Evaporator](https://www.codewars.com/kata/5506b230a11c0aeab3000c1f/typescript)~~
1. ~~[Diophantine Equation](https://www.codewars.com/kata/554f76dca89983cc400000bb/typescript)~~
1. ~~[Directions Reduction](https://www.codewars.com/kata/550f22f4d758534c1100025a/typescript)~~
1. ~~[Disease Spread](https://www.codewars.com/kata/566543703c72200f0b0000c9/typescript)~~
1. ~~[Disguised sequences (II)](https://www.codewars.com/kata/56fe17fcc25bf3e19a000292/typescript)~~
1. ~~[Drying Potatoes](https://www.codewars.com/kata/58ce8725c835848ad6000007/typescript)~~
1. ~~[Easy Diagonal](https://www.codewars.com/kata/559b8e46fa060b2c6a0000bf/typescript)~~
1. ~~[Easy Line](https://www.codewars.com/kata/56e7d40129035aed6c000632/typescript)~~
1. ~~[Easy wallpaper](https://www.codewars.com/kata/567501aec64b81e252000003/typescript)~~
1. ~~[Exclamation marks series #1: Remove a exclamation mark from the end of string](https://www.codewars.com/kata/57fae964d80daa229d000126/typescript)~~
1. ~~[Exclamation marks series #4: Remove all exclamation marks from sentence but ensure a exclamation mark at the end of string](https://www.codewars.com/kata/57faf12b21c84b5ba30001b0/typescript)~~
1. ~~[Find Maximum and Minimum Values of a List](https://www.codewars.com/kata/577a98a6ae28071780000989/typescript)~~
1. ~~[Find duplicates in array by properties keys in another array](https://www.codewars.com/kata/58cc070abd22e324b300002a/typescript)~~
1. ~~[Find the missing letter](https://www.codewars.com/kata/5839edaa6754d6fec10000a2/typescript)~~
1. ~~[Find the odd int](https://www.codewars.com/kata/54da5a58ea159efa38000836/typescript)~~
1. ~~[Find the position!](https://www.codewars.com/kata/5808e2006b65bff35500008f/typescript)~~
1. ~~[Find the smallest integer in the array](https://www.codewars.com/kata/55a2d7ebe362935a210000b2/typescript)~~
1. ~~[Find the smallest](https://www.codewars.com/kata/573992c724fc289553000e95/typescript)~~
1. ~~[Find the unique number](https://www.codewars.com/kata/585d7d5adb20cf33cb000235/typescript)~~
1. ~~[Find the unique string](https://www.codewars.com/kata/585d8c8a28bc7403ea0000c3/typescript)~~
1. ~~[Find unique in array by properties keys in another array](https://www.codewars.com/kata/58cc0705bd22e324b3000028/typescript)~~
1. ~~[Genetic Algorithm Series - #1 Generate](https://www.codewars.com/kata/567d609f1c16d7369c000008/typescript)~~
1. ~~[Genetic Algorithm Series - #2 Mutation](https://www.codewars.com/kata/567b39b27d0a4606a5000057/typescript)~~
1. ~~[Genetic Algorithm Series - #3 Crossover](https://www.codewars.com/kata/567d71b93f8a50f461000019/typescript)~~
1. ~~[Learning TypeScript. Advanced Types. Intersection Types](https://www.codewars.com/kata/5916c87540ef95d8e1000007/typescript)~~
1. ~~[Learning TypeScript. Advanced Types. Union Types](https://www.codewars.com/kata/59182a2f40ef95046400003c/typescript)~~
1. ~~[Learning TypeScript. Basic Types. Type Assertions](https://www.codewars.com/kata/5916b952e76dc9cbcb000066/typescript)~~
1. ~~[Learning TypeScript. Basic Types](https://www.codewars.com/kata/5914c6ee51f1d39b5600001c/typescript)~~
1. ~~[Learning TypeScript. Classes & Interfaces.  Setters](https://www.codewars.com/kata/590b85b745eaa415e10000b1/typescript)~~
1. ~~[Learning TypeScript. Classes & Interfaces. Abstract classes](https://www.codewars.com/kata/590cb67bc69e3a31d0000042/typescript)~~
1. ~~[Learning TypeScript. Classes & Interfaces. Implement interface methods](https://www.codewars.com/kata/591305520c6f9f5c93000052/typescript)~~
1. ~~[Learning TypeScript. Classes & Interfaces. Inheritance](https://www.codewars.com/kata/59138d93eefeaecdbe000031/typescript)~~
1. ~~[Learning TypeScript. Classes & Interfaces. Singletons](https://www.codewars.com/kata/591445324670baed3200008d/typescript)~~
1. ~~[Learning TypeScript. Mixins](https://www.codewars.com/kata/597277844998c50c9a000051/typescript)~~
1. ~~[Moves in squared strings (I)](https://www.codewars.com/kata/56dbe0e313c2f63be4000b25/typescript)~~
1. ~~[Moves in squared strings (II)](https://www.codewars.com/kata/56dbe7f113c2f63570000b86/typescript)~~
1. ~~[Moves in squared strings (III)](https://www.codewars.com/kata/56dbeec613c2f63be4000be6/typescript)~~
1. ~~[Moves in squared strings (IV)](https://www.codewars.com/kata/56dbf59b0a10feb08c000227/typescript)~~
1. ~~[Multiply](https://www.codewars.com/kata/50654ddff44f800200000004/typescript)~~
1. ~~[Mumbling](https://www.codewars.com/kata/5667e8f4e3f572a8f2000039/typescript)~~
1. ~~[Opposite number](https://www.codewars.com/kata/56dec885c54a926dcd001095/typescript)~~
1. ~~[Regex validate PIN code](https://www.codewars.com/kata/55f8a9c06c018a0d6e000132/typescript)~~
1. ~~[Simple Encryption #2 - Index-Difference](https://www.codewars.com/kata/5782b5ad202c0ef42f0012cb/typescript)~~
1. ~~[Simple Encryption #3 - Turn The Bits Around](https://www.codewars.com/kata/57d0329442e44e65e8000bb5/typescript)~~
1. ~~[Simple Encryption #4 - Qwerty](https://www.codewars.com/kata/57f14afa5f2f226d7d0000f4/typescript)~~
1. ~~[Training JS #29: methods of arrayObject---concat() and join()](https://www.codewars.com/kata/5731861d05d14d6f50000626/typescript)~~
1. ~~[Training JS #7: if..else and ternary operator](https://www.codewars.com/kata/57202aefe8d6c514300001fd/typescript)~~