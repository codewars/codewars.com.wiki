### Versions
0.17.0
### Test Frameworks
[unittest](https://nim-lang.org/docs/unittest.html)

#### Using Preloaded Code

Preloaded
```nim
proc f*(x, y: int): int = x + y
```

Solution
```nim
import setup # required
proc add*(x, y, z: int): int = f(x, y) + z
```

Tests
```nim
suite "add(x, y, z) using preloaded f(x, y)":
  test "works":
    check(add(1, 1, 1) == 3)
```

See [Nim documentation in codewars-runner-cli](https://github.com/Codewars/codewars-runner-cli/blob/master/documentation/environments/nim.md) for more information on *how* the test is executed.

### Timeout
12 seconds
### Packages
None
### Services
None
