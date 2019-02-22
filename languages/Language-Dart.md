### Versions

- 1.23
- 2.1

### Test Frameworks
[test](https://pub.dartlang.org/packages/test)

From Dart 2.1, files are no longer concatenated. Tests are written just like how you'd write outside of Codewars.

The solution belongs to a package named `solution`. So it can be imported from `package:solution/solution.dart` and the optional preloaded code provided by the kata author can be imported from `package:solution/preloaded.dart`.

**Example:**

```dart
int add(int a, int b) {
  return a + b;
}
```
```dart
import "package:test/test.dart";
import "package:solution/solution.dart";

void main() {
  test("add", () {
    expect(add(1, 1), equals(2));
  });
}
```

The output handler was rewritten from scratch so that test groups (see [`group()`](https://pub.dartlang.org/documentation/test_api/latest/test_api/group.html)) are now rendered with hierarchy like most of the languages on Codewars. This was backported to 1.23 as well.

See [their documentation](https://pub.dartlang.org/packages/test#writing-tests) for how to write tests.

### Timeout
12 seconds

### Packages
None 

### Services
None
