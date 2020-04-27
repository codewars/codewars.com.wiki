## Background

Julia 1.0 was added, existing Julia kata should be updated to work with 1.0.

## Common problems

- Add `.` before the `UserModule` in `using UserModule` in the tests
- Import the missing modules (e.g `Printf`)
- Things are renamed (e.g `shift!` -> `popfirst!`, `IntSet` -> `BitSet`, `contains` -> `occursin` (with arguments swapped))
- Method signature changes (e.g `replace`, `split`)
- For all `printf`s that uses user returned values, the user returned value should be wrapped with `repr()` to prevent `printf`-ing `nothing` which is an error since Julia 0.7

## List of Kata

+ [[5 kyu|List-of-Julia-Kata-to-Update#5-kyu]]

### 5 kyu

> 5kyu

1. [Decimal to Factorial and Back](https://www.codewars.com/kata/54e320dcebe1e583250008fd/julia)
1. [Some Egyptian fractions](https://www.codewars.com/kata/54f8693ea58bce689100065f/julia)