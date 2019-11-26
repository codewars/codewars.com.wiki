C++17 support was added, but the following kata needs manual update.

The most common reason of incompatibility seems to be the use of deprecated `std::random_shuffle`:

```cpp
std:random_suffle(vec.begin(), vec.end());
// needs to be changed to
std::shuffle(vec.begin(), vec.end(), std::mt19937(std::random_device()()));
```

1. [\[wiz\] \[problem 1\]  Find Value  in Text Data](https://www.codewars.com/kata/581d9655fafc8580110000ab/cpp)
1. [1-800-CODE-WAR](https://www.codewars.com/kata/5a3267b2ee1aaead3d000037/cpp)
1. [6 By 6 Skyscrapers](https://www.codewars.com/kata/5679d5a3f2272011d700000d/cpp)
1. [7×7 Skyscrapers](https://www.codewars.com/kata/5917a2205ffc30ec3a0000a8/cpp)
1. [ASCII Games: Warning: Ice!](https://www.codewars.com/kata/58f4cc4e43251b1be6000082/cpp)
1. [Birthday present](https://www.codewars.com/kata/5858e76fd41fc69335000093/cpp)
1. [Compare powers](https://www.codewars.com/kata/55b2549a781b5336c0000103/cpp)
1. [Compile time #3 itoa (number to string)](https://www.codewars.com/kata/5a79713d373c2e3b4a000199/cpp)
1. [Compile time #3.1 Make string](https://www.codewars.com/kata/5a7ab27bfd57772f4d001301/cpp)
1. [Decode the Morse code, for real](https://www.codewars.com/kata/54acd76f7207c6a2880012bb/cpp)
1. [Determine the logarithm base](https://www.codewars.com/kata/5ae1dcde9c0e489ae00019fc/cpp)
1. [Find most frequent element in a list](https://www.codewars.com/kata/59b1314d44a4b7b93b000073/cpp)
1. [LCM Cardinality](https://www.codewars.com/kata/5c45bef3b6adcb0001d3cc5f/cpp)
1. [Lucas numbers](https://www.codewars.com/kata/55a7de09273f6652b200002e/cpp)
1. [Ludic numbers](https://www.codewars.com/kata/5d06b607e1021600183f64f7/cpp)
1. [Multiplying numbers as strings](https://www.codewars.com/kata/55911ef14065454c75000062/cpp)
1. [N Linear](https://www.codewars.com/kata/5aa417aa4a6b344e2200009d/cpp)
1. [Passing through jugglers](https://www.codewars.com/kata/5db0c48c7eb433000ee7b6fc/cpp)
1. [Scramblies](https://www.codewars.com/kata/55c04b4cc56a697bb0000048/cpp)
1. [Secret Agent Time Travel Calculations](https://www.codewars.com/kata/5c1556f37f0627f75b0000d5/cpp)
1. [Separate The Wheat From The Chaff](https://www.codewars.com/kata/5bdcd20478d24e664d00002c/cpp)
1. [Simple string division II](https://www.codewars.com/kata/5b8be3ae36332f341e00015e/cpp)
1. [Smallest possible sum ](https://www.codewars.com/kata/52f677797c461daaf7000740/cpp)
1. [Smooth numbers](https://www.codewars.com/kata/5b2f6ad842b27ea689000082/cpp)
1. [Sort](https://www.codewars.com/kata/59562411b6819f7fe3000611/cpp)
1. [String subpattern recognition II](https://www.codewars.com/kata/5a4a391ad8e145cdee0000c4/cpp)
1. [String subpattern recognition III](https://www.codewars.com/kata/5a4a2973d8e14586c700000a/cpp)
1. [Sums of Parts](https://www.codewars.com/kata/5ce399e0047a45001c853c2b/cpp)

### Updated

1. ~~[Anagram Detection](https://www.codewars.com/kata/529eef7a9194e0cbc1000255/cpp)~~
1. ~~[Areas of Voronoi cells](https://www.codewars.com/kata/58bf8041aa4014a09e000013/cpp)~~
1. ~~[Assembler interpreter (part II)](https://www.codewars.com/kata/58e61f3d8ff24f774400002c/cpp)~~
1. ~~[Build Tower](https://www.codewars.com/kata/576757b1df89ecf5bd00073b/cpp)~~
1. ~~[Burrows-Wheeler-Transformation](https://www.codewars.com/kata/54ce4c6804fcc440a1000ecb/cpp)~~
1. ~~[Cat and Mouse - Harder Version](https://www.codewars.com/kata/57ee2a1b7b45efcf700001bf/cpp)~~
1. ~~[Character frequency](https://www.codewars.com/kata/53e895e28f9e66a56900011a/cpp)~~
1. ~~[Delete occurrences of an element if it occurs more than n times](https://www.codewars.com/kata/554ca54ffa7d91b236000023/cpp)~~
1. ~~[Even numbers in an array](https://www.codewars.com/kata/5a431c0de1ce0ec33a00000c/cpp)~~
1. ~~[Find The Parity Outlier](https://www.codewars.com/kata/5526fc09a1bbd946250002dc/cpp)~~
1. ~~[Find the Missing Number](https://www.codewars.com/kata/57f5e7bd60d0a0cfd900032d/cpp)~~
1. ~~[Find the odd int](https://www.codewars.com/kata/54da5a58ea159efa38000836/cpp)~~
1. ~~[Highest Scoring Word](https://www.codewars.com/kata/57eb8fcdf670e99d9b000272/cpp)~~
1. ~~[Highest and Lowest](https://www.codewars.com/kata/554b4ac871d6813a03000035/cpp)~~
1. ~~[How many feelings?](https://www.codewars.com/kata/5a33ec23ee1aaebecf000130/cpp)~~
1. ~~[Playing with digits](https://www.codewars.com/kata/5552101f47fc5178b1000050/cpp)~~
1. ~~[Possiblities Array](https://www.codewars.com/kata/59b710ed70a3b7dd8f000027/cpp)~~
1. ~~[Prize Draw](https://www.codewars.com/kata/5616868c81a0f281e500005c/cpp)~~
1. ~~[SNAP](https://www.codewars.com/kata/5b49cc5a578c6ab6b200004c/cpp)~~
1. ~~[Shortest Knight Path](https://www.codewars.com/kata/549ee8b47111a81214000941/cpp)~~
1. ~~[Simpler Interactive Interpreter](https://www.codewars.com/kata/53005a7b26d12be55c000243/cpp)~~
1. ~~[Some Egyptian fractions](https://www.codewars.com/kata/54f8693ea58bce689100065f/cpp)~~
1. ~~[Sort and Star](https://www.codewars.com/kata/57cfdf34902f6ba3d300001e/cpp)~~
1. ~~[Sort array by string length](https://www.codewars.com/kata/57ea5b0b75ae11d1e800006c/cpp)~~
1. ~~[Take a Ten Minute Walk](https://www.codewars.com/kata/54da539698b8a2ad76000228/cpp)~~
1. ~~[Tic-Tac-Toe-like table Generator](https://www.codewars.com/kata/5b817c2a0ce070ace8002be0/cpp)~~
1. ~~[Double Cola](https://www.codewars.com/kata/551dd1f424b7a4cdae0001f0/cpp)~~