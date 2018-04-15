### Versions

2.12.3

### Test Frameworks

- [ScalaTest](http://www.scalatest.org/)

Use `@RunWith` until the switch is complete.
```scala
import org.junit.runner.RunWith
import org.scalatest.junit.JUnitRunner
@RunWith(classOf[JUnitRunner])
class ExampleSpec extends FunSpec {
}
```

- ~~JUnit4~~ (no longer supported, existing contents are currently being translated to ScalaTest)

### Timeout

27 seconds

### Packages

None

### Services

None
