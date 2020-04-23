C++17 support was added, but the following kata needs manual update.

These are grouped by common errors.

#### No matching constructor for initialization of `std::mt19937` or `std::mt19937_64`

The following copy&pasted code:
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
with error
```
main.cpp:24:23: error: no matching constructor for initialization of 'std::mt19937' (aka 'mersenne_twister_engine<unsigned long, 32,
 624, 397, 31, 2567483615UL, 11, 4294967295UL, 7, 2636928640UL, 15, 4022730752UL, 18, 1812433253UL>')
  static std::mt19937 engine{s};
                      ^     ~~~
```
can be replaced with
```cpp
#include <random>
auto randint(int min, int max) {
  static std::random_device rd;
  static std::mt19937 rng(rd());
  std::uniform_int_distribution<int> uni(min, max);
  return uni(rng);
}
```
from https://stackoverflow.com/a/19728404. Feel free to update/add snippets.

1. [Sort](https://www.codewars.com/kata/59562411b6819f7fe3000611/cpp) _Should be retired instead because there are plenty of workarounds and it's not a good idea anyway_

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
1. [Simple assembler interpreter](https://www.codewars.com/kata/58e24788e24ddee28e000053/cpp)
    - Sometimes fails?
1. [Solve the equation: ( N * x) % M == 1.](https://www.codewars.com/kata/5b26780042b27e6bf0000061/cpp)
    - Timeouts
    - Shift count >= width of type
1. [Sums of Perfect Squares](https://www.codewars.com/kata/5a3af5b1ee1aaeabfe000084/cpp)
    - Sometimes fails?
1. [Wave Sorting](https://www.codewars.com/kata/596f28fd9be8ebe6ec0000c1/cpp)
    - Crashes