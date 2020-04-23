### Versions

- Clang 3.8 C++14 (`-std=c++14 -stdlib=libc++ -pthread -lm -lcrypto -ldl -Wno-everything`)
  - _Warnings are disabled for historical reasons_
- Clang 8 C++17 (`-std=c++17 -pthread -lm -lcrypto -ldl -O2 -Wall -Wextra`) with `libstdc++-9`

### Test Frameworks

- [Igloo](https://github.com/joakimkarlsson/igloo)

> Igloo uses assertion library [snowhouse](https://github.com/banditcpp/snowhouse).
> - `Clang 8 C++17`: [v3.1.1](https://github.com/banditcpp/snowhouse/releases/tag/v3.1.1)
> - `Clang 3.8 C++14`: exact version is unknown ([code](https://github.com/Codewars/codewars-runner-cli/tree/aeb3c44d46f72d732d3d776d5c299b3ac2f6f6be/frameworks/cpp/igloo/external/snowhouse/snowhouse))

Some changes were made in order to produce output for Codewars and support C++17 ([diff](https://github.com/joakimkarlsson/igloo/compare/master...codewars:codewars)). The version used by C++14 is [here](https://github.com/Codewars/codewars-runner-cli/tree/aeb3c44d46f72d732d3d776d5c299b3ac2f6f6be/frameworks/cpp/igloo).

### Timeout
12 seconds

### Packages
None

### Services
None
