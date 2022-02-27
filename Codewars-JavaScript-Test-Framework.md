**DEPRECATED** Do not use this for new kata. Use [Mocha](https://mochajs.org/) + [Chai](https://www.chaijs.com/) instead. See [JavaScript Authoring](https://docs.codewars.com/languages/javascript/authoring/) doc, and [JavaScript](https://github.com/Codewars/codewars.com/wiki/Language-JavaScript) page.

### Basic Setup

```javascript
describe("Example Tests", function() {
  it("Example Test Case", function() {
    Test.assertEquals(add(1, 1), 2, "optional message");
  });
});
```

### Assertions

#### `Test.assertEquals(actual, expected[, msg])`

Checks that the actual value equals (`===`) the expected value.

#### `Test.assertNotEquals(actual, unexpected[, msg])`

Checks that the actual value does not equal (`!==`) the unexpected value.

#### `Test.assertSimilar(actual, expected[, msg])`

Checks that the actual value equals (`===`) the expected value.

[`Test.inspect`](#testinspectobject) is used to wrap the values being tested,
allowing for similar values to be considered the same.

#### `Test.assertNotSimilar(actual, unexpected[, msg])`

Checks that the actual value does not equal (`!==`) the unexpected value.

[`Test.inspect`](#testinspectobject) is used to wrap the values being tested,
allowing for similar values to be considered the same.

#### `Test.assertDeepEquals(actual, expected[, msg])`

Checks that the actual value equals the expected value by performing deep comparison.

Unlike [`Test.assertSimilar`](#testassertsimilaractual-expected-msg), values are not turned into strings.

#### `Test.assertNotDeepEquals(actual, unexpected[, msg])`

Checks that the actual value does not equal the unexpected value by performing deep comparison.

Unlike [`Test.assertNotSimilar`](#testassertnotsimilaractual-unexpected-msg), values are not turned into strings.

#### `Test.assertApproxEquals(actual, expected[, msg])`

Compares two floating point values and checks whether they are approximately equal to each other.

#### `Test.assertNotApproxEquals(actual, expected[, msg])`

Compares two floating point values and checks whether they are sufficiently different from each other.


#### `Test.assertContains(actual, expected[, msg])`

Checks that the actual value contains the expected element.

#### `Test.assertNotContains(actual, unexpected[, msg])`

Checks that the actual value does not contain the unexpected element.

#### `Test.expectError([msg, ]fn)`

Checks that `fn` throws.

#### `Test.expectNoError([msg, ]fn)`

Checks that `fn` does not throw.

#### `Test.expect(passed[, msg])`

Core assertion method testing if `passed` is truthy.

### Utilities

#### `Test.inspect(object)`

Returns a string representation of the object.

#### `Test.randomize(array)`

Returns a shuffled array (new array).

#### `Test.randomNumber()`

Returns a random integer between 0-100 (inclusive).

#### `Test.randomToken()`

Returns a random string of characters.
- Length range: between 1-9 (inclusive)
- Character range: digits (0-9) and lowercase letters (a-z)

#### `Test.sample(array)`

Returns a single, randomly chosen item from an array.
