C++17 support was added, but the following kata needs manual update.

These are grouped by common causes.

#### No matching constructor for initialization of `std::mt19937` or `std::mt19937_64`

Copy&Pasted code:
```cpp
#include <random>
struct seeder{
  template<typename T>
  void generate(T begin, T end) const {
    for (std::random_device r; begin != end; begin++) *begin = r();
  }
};

auto& prng_engine(){
  seeder s;
  static std::mt19937 engine{s};
  return engine;
}

auto randint(int a, int b){
  std::uniform_int_distribution<> dist{a, b};
  return dist(prng_engine());
}
```
```
main.cpp:24:23: error: no matching constructor for initialization of 'std::mt19937' (aka 'mersenne_twister_engine<unsigned long, 32,
 624, 397, 31, 2567483615UL, 11, 4294967295UL, 7, 2636928640UL, 15, 4022730752UL, 18, 1812433253UL>')
  static std::mt19937 engine{s};
                      ^     ~~~
/usr/bin/../lib/gcc/x86_64-linux-gnu/9/../../../../include/c++/9/bits/random.h:461:11: note: candidate constructor (the implicit copy
 constructor) not viable: no known conversion from 'seeder' to 'const std::mersenne_twister_engine<unsigned long, 32, 624, 397, 31,
 2567483615, 11, 4294967295, 7, 2636928640, 15, 4022730752, 18, 1812433253>' for 1st argument
    class mersenne_twister_engine
          ^
/usr/bin/../lib/gcc/x86_64-linux-gnu/9/../../../../include/c++/9/bits/random.h:461:11: note: candidate constructor (the implicit move
 constructor) not viable: no known conversion from 'seeder' to 'std::mersenne_twister_engine<unsigned long, 32, 624, 397, 31,
 2567483615, 11, 4294967295, 7, 2636928640, 15, 4022730752, 18, 1812433253>' for 1st argument
/usr/bin/../lib/gcc/x86_64-linux-gnu/9/../../../../include/c++/9/bits/random.h:519:7: note: candidate constructor not viable: no known
 conversion from 'seeder' to 'std::mersenne_twister_engine<unsigned long, 32, 624, 397, 31, 2567483615, 11, 4294967295, 7, 2636928640,
 15, 4022730752, 18, 1812433253>::result_type' (aka 'unsigned long') for 1st argument
      mersenne_twister_engine(result_type __sd)
      ^
/usr/bin/../lib/gcc/x86_64-linux-gnu/9/../../../../include/c++/9/bits/random.h:530:9: note: candidate template ignored: substitution
 failure [with _Sseq = seeder]: no type named 'result_type' in 'seeder'
        mersenne_twister_engine(_Sseq& __q)
        ^
/usr/bin/../lib/gcc/x86_64-linux-gnu/9/../../../../include/c++/9/bits/random.h:516:7: note: candidate constructor not viable: requires
 0 arguments, but 1 was provided
      mersenne_twister_engine() : mersenne_twister_engine(default_seed) { }
      ^
```

1. [All Star Code Challenge #18](https://www.codewars.com/kata/5865918c6b569962950002a1/cpp)
1. [Alphabet symmetry](https://www.codewars.com/kata/59d9ff9f7905dfeed50000b0/cpp)
1. [Alphabetized](https://www.codewars.com/kata/5970df092ef474680a0000c9/cpp)
1. [Anagram Detection](https://www.codewars.com/kata/529eef7a9194e0cbc1000255/cpp)
1. [Array plus array](https://www.codewars.com/kata/5a2be17aee1aaefe2a000151/cpp)
1. [Beginner friendly: remove the letter o](https://www.codewars.com/kata/58d3dd53b0fe8c9ac10000b3/cpp)
1. [Bit Counting](https://www.codewars.com/kata/526571aae218b8ee490006f4/cpp)
1. [Boiled Eggs](https://www.codewars.com/kata/52b5247074ea613a09000164/cpp)
1. [Calculate Monthly Mortgage Payment](https://www.codewars.com/kata/5886677b9a08e2f9c90000c7/cpp)
1. [Cat and Mouse - Harder Version](https://www.codewars.com/kata/57ee2a1b7b45efcf700001bf/cpp)
1. [Cat years, Dog years](https://www.codewars.com/kata/5a6663e9fd56cb5ab800008b/cpp)
1. [Compare powers](https://www.codewars.com/kata/55b2549a781b5336c0000103/cpp)
1. [Correct the mistakes of the character recognition software](https://www.codewars.com/kata/577bd026df78c19bca0002c0/cpp)
1. [Create Phone Number](https://www.codewars.com/kata/525f50e3b73515a6db000b83/cpp)
1. [Custom Christmas Tree III: the center of leaves](https://www.codewars.com/kata/5a4076f3e1ce0ee6d4000010/cpp)
1. [Dominant array elements](https://www.codewars.com/kata/5a04133e32b8b998dc000089/cpp)
1. [Duck Shoot - Easy Version](https://www.codewars.com/kata/57d27a0a26427672b900046f/cpp)
1. [English beggars](https://www.codewars.com/kata/59590976838112bfea0000fa/cpp)
1. [Epoch Date String](https://www.codewars.com/kata/58ac8dfe15152f70370002d0/cpp)
1. [Even numbers in an array](https://www.codewars.com/kata/5a431c0de1ce0ec33a00000c/cpp)
1. [Factorial decomposition](https://www.codewars.com/kata/5a045fee46d843effa000070/cpp)
1. [Fake Binary](https://www.codewars.com/kata/57eae65a4321032ce000002d/cpp)
1. [Find heavy ball - level: conqueror](https://www.codewars.com/kata/54404a06cf36258b08000364/cpp)
1. [Find heavy ball - level: master](https://www.codewars.com/kata/544034f426bc6adda200000e/cpp)
1. [Find heavy ball - level: novice](https://www.codewars.com/kata/544047f0cf362503e000036e/cpp)
1. [Find the odd int](https://www.codewars.com/kata/54da5a58ea159efa38000836/cpp)
1. [Fix string case](https://www.codewars.com/kata/5b180e9fedaa564a7000009a/cpp)
1. [Highest and Lowest](https://www.codewars.com/kata/554b4ac871d6813a03000035/cpp)
1. [How Many Unique Consonants?](https://www.codewars.com/kata/5a19226646d843de9000007d/cpp)
1. [Jackie's Game](https://www.codewars.com/kata/59a727dad0a5fff37f0000cd/cpp)
1. [Life without primes](https://www.codewars.com/kata/59f8750ac374cba8f0000033/cpp)
1. [Longest palindrome](https://www.codewars.com/kata/5a0178f66f793bc5b0001728/cpp)
1. [LZ78 compression](https://www.codewars.com/kata/5db42a943c3c65001dcedb1a/cpp)
1. [Max number of people and year in a specific place](https://www.codewars.com/kata/5c01c1525486bf12bd0001cd/cpp)
1. [Mid-Endian numbers](https://www.codewars.com/kata/5b3e3ca99c9a75a62400016d/cpp)
1. [Minimum and Maximum Product of k Elements - Advanced](https://www.codewars.com/kata/5b05867c87566a947a00001c/cpp)
1. [N smallest elements in original order](https://www.codewars.com/kata/5aec1ed7de4c7f3517000079/cpp)
1. [Number Format](https://www.codewars.com/kata/565c4e1303a0a006d7000127/cpp)
1. [Number of measurements to spot the counterfeit coin](https://www.codewars.com/kata/59530d2401d6039f8600001f/cpp)
1. [Number of People in the Bus](https://www.codewars.com/kata/5648b12ce68d9daa6b000099/cpp)
1. [Odd Not Prime](https://www.codewars.com/kata/5a9996fa8e503f2b4a002e7a/cpp)
1. [Ore Numbers](https://www.codewars.com/kata/55ba95a17970ff3e80000064/cpp)
1. [ORing arrays](https://www.codewars.com/kata/5ac5e9aa3853da25d9000102/cpp)
1. [Possibilities of throwing a coin n times](https://www.codewars.com/kata/5ad6266b673f2f067b000004/cpp)
1. [Possiblities Array](https://www.codewars.com/kata/59b710ed70a3b7dd8f000027/cpp)
1. [Principal Diagonal   |  VS  |   Secondary Diagonal](https://www.codewars.com/kata/5a8c1b06fd5777d4c00000dd/cpp)
1. [Queue time counter](https://www.codewars.com/kata/5b538734beb8654d6b00016d/cpp)
1. [Queue time counter [hard core version]](https://www.codewars.com/kata/5b56fdf94c82f1f1c3000cd3/cpp)
1. [Random case](https://www.codewars.com/kata/57073869924f34185100036d/cpp)
1. [Relatively Prime Numbers](https://www.codewars.com/kata/56b0f5f84de0afafce00004e/cpp)
1. [Remove exclamation marks](https://www.codewars.com/kata/57a0885cbb9944e24c00008e/cpp)
1. [Reverse a Number](https://www.codewars.com/kata/555bfd6f9f9f52680f0000c5/cpp)
1. [Saint Petersburg Paradox Model](https://www.codewars.com/kata/5b830cce4a6acaddf90000b8/cpp)
1. [Scramblies](https://www.codewars.com/kata/55c04b4cc56a697bb0000048/cpp)
1. [Screen Locking Patterns](https://www.codewars.com/kata/585894545a8a07255e0002f1/cpp)
1. [Simple Fun #22: Is Smooth?](https://www.codewars.com/kata/5886d35d4703f125a6000008/cpp)
1. [Simple string indices](https://www.codewars.com/kata/5a24254fe1ce0ec2eb000078/cpp)
1. [Simple time difference](https://www.codewars.com/kata/5b76a34ff71e5de9db0000f2/cpp)
1. [Smallest possible sum ](https://www.codewars.com/kata/52f677797c461daaf7000740/cpp)
1. [Smooth numbers](https://www.codewars.com/kata/5b2f6ad842b27ea689000082/cpp)
1. [Sort](https://www.codewars.com/kata/59562411b6819f7fe3000611/cpp)
1. [Spanish Conjugator](https://www.codewars.com/kata/5a81b78d4a6b344638000183/cpp)
1. [Split By Value](https://www.codewars.com/kata/5a433c7a8f27f23bb00000dc/cpp)
1. [String subpattern recognition I](https://www.codewars.com/kata/5a49f074b3bfa89b4c00002b/cpp)
1. [String subpattern recognition II](https://www.codewars.com/kata/5a4a391ad8e145cdee0000c4/cpp)
1. [String subpattern recognition III](https://www.codewars.com/kata/5a4a2973d8e14586c700000a/cpp)
1. [Sub-array elements sum](https://www.codewars.com/kata/5b5e0ef007a26632c400002a/cpp)
1. [Sum of odd numbers](https://www.codewars.com/kata/55fd2d567d94ac3bc9000064/cpp)
1. [Sums of Parts](https://www.codewars.com/kata/5ce399e0047a45001c853c2b/cpp)
1. [Sweet Dreams are Made of Cheese](https://www.codewars.com/kata/5ab7ee556a176b1043000047/cpp)
1. [Take a Ten Minute Walk](https://www.codewars.com/kata/54da539698b8a2ad76000228/cpp)
1. [Testing the Porges hypothesis](https://www.codewars.com/kata/5adf3cd70774db8e8c000007/cpp)
1. [The Clockwise Spiral](https://www.codewars.com/kata/536a155256eb459b8700077e/cpp)
1. [The Feast of Many Beasts](https://www.codewars.com/kata/5aa736a455f906981800360d/cpp)
1. [The Fool's day](https://www.codewars.com/kata/59a3f82749ae65de2c000050/cpp)
1. [The wheat/rice and chessboard problem](https://www.codewars.com/kata/5b0d67c1cb35dfa10b0022c7/cpp)
1. [Tic-Tac-Toe-like table Generator](https://www.codewars.com/kata/5b817c2a0ce070ace8002be0/cpp)
1. [Two Sum](https://www.codewars.com/kata/52c31f8e6605bcc646000082/cpp)
1. [Unique In Order](https://www.codewars.com/kata/54e6533c92449cc251001667/cpp)
1. [V     A     P     O     R     C     O     D     E](https://www.codewars.com/kata/5966eeb31b229e44eb00007a/cpp)


#### No member named 'str' in `std::basic_ostream<char>`

1. [Common Denominators](https://www.codewars.com/kata/54d7660d2daf68c619000d95/cpp)
1. [Fantabulous Birthday](https://www.codewars.com/kata/5be83eb488c754f304000185/cpp)
1. [Ferry Loading](https://www.codewars.com/kata/5b9a6d77d16ffeea92000102/cpp)
1. [Or And](https://www.codewars.com/kata/5bc6f4534be9777fae000028/cpp)
1. [Primes in numbers](https://www.codewars.com/kata/54d512e62a5e54c96200019e/cpp)
1. [Some Egyptian fractions](https://www.codewars.com/kata/54f8693ea58bce689100065f/cpp)
1. [Splitting Numbers ](https://www.codewars.com/kata/5b7d72b77a2013975700015c/cpp)
1. [Sum by Factors](https://www.codewars.com/kata/54d496788776e49e6b00052f/cpp)


#### Ambiguity

1. [1-800-CODE-WAR](https://www.codewars.com/kata/5a3267b2ee1aaead3d000037/cpp)
    - Ambiguous partial specializations of `Stringizer`
1. [6 By 6 Skyscrapers](https://www.codewars.com/kata/5679d5a3f2272011d700000d/cpp)
    - Reference to `byte` is ambiguous
1. [7×7 Skyscrapers](https://www.codewars.com/kata/5917a2205ffc30ec3a0000a8/cpp)
    - Reference to `byte` is ambiguous

#### `static_assert`

1. [Compile time #3 itoa (number to string)](https://www.codewars.com/kata/5a79713d373c2e3b4a000199/cpp)
    - `static_assert` expression is not an integral constant expression
1. [Compile time #3.1 Make string](https://www.codewars.com/kata/5a7ab27bfd57772f4d001301/cpp)
    - `static_assert` expression is not an integral constant expression

#### Others

1. [[wiz] [problem 1]  Find Value  in Text Data](https://www.codewars.com/kata/581d9655fafc8580110000ab/cpp)
1. [ASCII Games: Warning: Ice!](https://www.codewars.com/kata/58f4cc4e43251b1be6000082/cpp)
    - Non-constant-expression cannot be narrowed from type 'unsigned long' to 'int' in initializer list
1. [Basics 09: Shifting Bits, right...?](https://www.codewars.com/kata/56c1c1e4876de7e0cb000a10/cpp)
    - Exit code not zero
    - Shift count >= width of type
1. [Basics 10: Shifting Bits, left...?](https://www.codewars.com/kata/56c1c1ed0e10121d77000a56/cpp)
    - Exit code not zero
    - Shift count >= width of type
1. [Correct my English - Series #1 - Capitalization and Full-Stops](https://www.codewars.com/kata/5ae94e64783bb4b6a300007b/cpp)
    - Exit code not zero
1. [Decode the Morse code, for real](https://www.codewars.com/kata/54acd76f7207c6a2880012bb/cpp)
    - Sometimes fails
1. [Matrix Square Up,  B!](https://www.codewars.com/kata/5a972f30ba1bb5a2590000a0/cpp)
    - `std::bad_alloc`
1. [Passing through jugglers](https://www.codewars.com/kata/5db0c48c7eb433000ee7b6fc/cpp)
    - Non-constant-expression cannot be narrowed from type 'unsigned long' to 'int' in initializer list
1. [Shortest Knight Path](https://www.codewars.com/kata/549ee8b47111a81214000941/cpp)
    - Timeouts
1. [Simple assembler interpreter](https://www.codewars.com/kata/58e24788e24ddee28e000053/cpp)
    - Sometimes fails?
1. [Solve the equation: ( N * x) % M == 1.](https://www.codewars.com/kata/5b26780042b27e6bf0000061/cpp)
    - Timeouts
    - Shift count >= width of type
1. [Sums of Perfect Squares](https://www.codewars.com/kata/5a3af5b1ee1aaeabfe000084/cpp)
    - Sometimes fails?
1. [Wave Sorting](https://www.codewars.com/kata/596f28fd9be8ebe6ec0000c1/cpp)
    - Crashes

## Updated

#### ~~No member named 'chrono' in namespace 'std'~~
1. ~~[80's Kids #2: Help ALF Find His Spaceship](https://www.codewars.com/kata/5660aa3d5e011dfd6e000063/cpp)~~
1. ~~[80's Kids #5: You Can't Do That on Television](https://www.codewars.com/kata/5667525f0f157f7a0a000004/cpp)~~
1. ~~[Array - squareUp b!](https://www.codewars.com/kata/5a8bcd980025e99381000099/cpp)~~
1. ~~[Car Park Escape](https://www.codewars.com/kata/591eab1d192fe0435e000014/cpp)~~
1. ~~[Cogs](https://www.codewars.com/kata/59e1b9ce7997cbecb9000014/cpp)~~
1. ~~[Cogs 2](https://www.codewars.com/kata/59e72bdcfc3c4974190000d9/cpp)~~
1. ~~[Curing Arachnophobia](https://www.codewars.com/kata/5bc73331797b005d18000255/cpp)~~
1. ~~[FIXME: Hello](https://www.codewars.com/kata/5b0a80ce84a30f4762000069/cpp)~~
1. ~~[Frequency Analysis With Buckets](https://www.codewars.com/kata/5ac95cb05624bac42e000005/cpp)~~
1. ~~[Fruit Machine](https://www.codewars.com/kata/590adadea658017d90000039/cpp)~~
1. ~~[Heroes of Might & Magic II:  One-on-One](https://www.codewars.com/kata/5b114e854de8651b6b000123/cpp)~~
1. ~~[How long should you cook this for?](https://www.codewars.com/kata/5aefd0a686d075d5f3000091/cpp)~~
1. ~~[How many times does it contain?](https://www.codewars.com/kata/584466950d3bedb9b300001f/cpp)~~
1. ~~[Letterbox Paint-Squad](https://www.codewars.com/kata/597d75744f4190857a00008d/cpp)~~
1. ~~[longest_palindrome](https://www.codewars.com/kata/54bb6f887e5a80180900046b/cpp)~~
1. ~~[Not prime numbers](https://www.codewars.com/kata/5a9a70cf5084d74ff90000f7/cpp)~~
1. ~~[Odd-Even String Sort](https://www.codewars.com/kata/580755730b5a77650500010c/cpp)~~
1. ~~[Password System](https://www.codewars.com/kata/57a23e3753ba332b8e0008da/cpp)~~
1. ~~[Photocopy decay](https://www.codewars.com/kata/5b6fcd9668cb2e282d00000f/cpp)~~
1. ~~[Print number with character](https://www.codewars.com/kata/5bc5c0f8eba26e792400012a/cpp)~~
1. ~~[Rock Off!](https://www.codewars.com/kata/5b097da6c3323ac067000036/cpp)~~
1. ~~[Simple Fun #176: Reverse Letter](https://www.codewars.com/kata/58b8c94b7df3f116eb00005b/cpp)~~
1. ~~[Simple Fun #27: Rectangle Rotation](https://www.codewars.com/kata/5886e082a836a691340000c3/cpp)~~
1. ~~[Simple Fun #37:  House Numbers Sum](https://www.codewars.com/kata/58880c6e79a0a3e459000004/cpp)~~
1. ~~[Simple Fun #74: Growing Plant](https://www.codewars.com/kata/58941fec8afa3618c9000184/cpp)~~
1. ~~[Simple letter removal](https://www.codewars.com/kata/5b728f801db5cec7320000c7/cpp)~~
1. ~~[Simple prime streaming](https://www.codewars.com/kata/5a908da30025e995880000e3/cpp)~~
1. ~~[Sort - one, three, two](https://www.codewars.com/kata/56f4ff45af5b1f8cd100067d/cpp)~~
1. ~~[Stacked Balls - 2D](https://www.codewars.com/kata/5bb804397274c772b40000ca/cpp)~~
1. ~~[Stacked Balls - 3D (square base)](https://www.codewars.com/kata/5bb493932ce53339dc0000c2/cpp)~~
1. ~~[Stacked Balls - 3D (triangle base)](https://www.codewars.com/kata/5bbad1082ce5333f8b000006/cpp)~~
1. ~~[Sum of differences between products and LCMs](https://www.codewars.com/kata/56e56756404bb1c950000992/cpp)~~
1. ~~[The Deaf Rats of Hamelin](https://www.codewars.com/kata/598106cb34e205e074000031/cpp)~~
1. ~~[Tic-Tac-Toe (3D)](https://www.codewars.com/kata/5aa67541373c2e69a20000c9/cpp)~~
1. ~~[TV Remote](https://www.codewars.com/kata/5a5032f4fd56cb958e00007a/cpp)~~
1. ~~[TV Remote (shift and space)](https://www.codewars.com/kata/5b277e94b6989dd1d9000009/cpp)~~
1. ~~[TV Remote (symbols)](https://www.codewars.com/kata/5b3077019212cbf803000057/cpp)~~
1. ~~[TV Remote (wrap)](https://www.codewars.com/kata/5b2c2c95b6989da552000120/cpp)~~

#### ~~No member named 'time' in namespace 'std'~~
1. ~~[Blaine is a pain](https://www.codewars.com/kata/59b47ff18bcb77a4d1000076/cpp)~~
1. ~~[Cut the cake](https://www.codewars.com/kata/586214e1ef065414220000a8/cpp)~~
1. ~~[Don't give me five!](https://www.codewars.com/kata/5813d19765d81c592200001a/cpp)~~
1. ~~[Fun with operators](https://www.codewars.com/kata/5813084c6858b6ba7b00006a/cpp)~~
1. ~~[Fun with trees: array to tree](https://www.codewars.com/kata/57e5a6a67fbcc9ba900021cd/cpp)~~
1. ~~[Fun with trees: max sum](https://www.codewars.com/kata/57e5279b7cf1aea5cf000359/cpp)~~
1. ~~[Gerrymander Solver](https://www.codewars.com/kata/5a70285ab17101627a000024/cpp)~~
1. ~~[Mean vs. Median](https://www.codewars.com/kata/5806445c3f1f9c2f72000031/cpp)~~
1. ~~[MOD 256 without the MOD operator](https://www.codewars.com/kata/581e1d083a4820eb4f00004f/cpp)~~
1. ~~[Sliding Puzzle Solver](https://www.codewars.com/kata/5a20eeccee1aae3cbc000090/cpp)~~
1. ~~[Sorted? yes? no? how?](https://www.codewars.com/kata/580a4734d6df748060000045/cpp)~~
1. ~~[The boolean order](https://www.codewars.com/kata/59eb1e4a0863c7ff7e000008/cpp)~~
1. ~~[Power Trader [PART 1]: Product hours](https://www.codewars.com/kata/582e2448fe38019857000038/cpp)~~

#### ~~Use of undeclared identifier `ULLONG_MAX` `INT_MAX` `ULLONG_MAX`~~
1. ~~[Easy Diagonal](https://www.codewars.com/kata/559b8e46fa060b2c6a0000bf/cpp)~~
1. ~~[LCM Cardinality](https://www.codewars.com/kata/5c45bef3b6adcb0001d3cc5f/cpp)~~
1. ~~[Perimeter of squares in a rectangle](https://www.codewars.com/kata/559a28007caad2ac4e000083/cpp)~~

#### ~~Use of undeclared identifier `strcpy`/`strlen`/`strcat`/`strcmp`~~
1. ~~[Balanced Number (Special Numbers Series #1 ) ](https://www.codewars.com/kata/5a4e3782880385ba68000018/cpp)~~
1. ~~[C Puzzle: Pointer Monster](https://www.codewars.com/kata/59cf6087aeb284909d00009c/cpp)~~
1. ~~[Form The Largest ](https://www.codewars.com/kata/5a4ea304b3bfa89a9900008e/cpp)~~
1. ~~[GA-DE-RY-PO-LU-KI cypher](https://www.codewars.com/kata/592a6ad46d6c5a62b600003f/cpp)~~
1. ~~[GA-DE-RY-PO-LU-KI cypher vol 2](https://www.codewars.com/kata/592b7b16281da94068000107/cpp)~~
1. ~~[STRONGN  Strong Number (Special Numbers Series #2)  ](https://www.codewars.com/kata/5a4d303f880385399b000001/cpp)~~
1. ~~[Tidy Number (Special Numbers Series  #9)](https://www.codewars.com/kata/5a87449ab1710171300000fd/cpp)~~

#### ~~Use of undeclared identifier `memset`/`memcmp`~~
1. ~~[Compose protocol packet](https://www.codewars.com/kata/5af31e67252e668be2000120/cpp)~~
1. ~~[Fiber Optic Network](https://www.codewars.com/kata/5a288fe68882f3cb420000e0/cpp)~~

#### `static_assert`
1. ~~[Sqrt approximation](https://www.codewars.com/kata/52ecde1244751a799b00018a/cpp)~~
    - `static_assert` failed in `std::uniform_int_distribution`

#### Others

1. ~~[Base -2](https://www.codewars.com/kata/54c14c1b86b33df1ff000026/cpp)~~
1. ~~[Determine the logarithm base](https://www.codewars.com/kata/5ae1dcde9c0e489ae00019fc/cpp)~~
1. ~~[Secret Agent Time Travel Calculations](https://www.codewars.com/kata/5c1556f37f0627f75b0000d5/cpp)~~