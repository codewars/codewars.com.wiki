### Status

Unreleased

### Versions

4.0

### Test Frameworks

[utest](https://github.com/haxe-utest/utest)

#### Example

```haxe
// src/Example.hx
class Example {
  public static function add(a:Int, b:Int):Int {
    return a + b;
  }
}
```

```haxe
// tests/ExampleTest.hx
import utest.Assert;

class ExampleTest extends utest.Test {
  function testExample() {
    Assert.equals(Example.add(1, 1), 2);
  }
}
```

The optional preloaded code is a separate module that you can import.

### Timeout

12 seconds

### Packages

None

### Services

None
