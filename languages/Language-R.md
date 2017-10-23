### Versions
3.4.1
### Test Frameworks
[testthat](https://github.com/hadley/testthat)

#### Using Preloaded Code

Preloaded
```R
f <- function(a, b) { a + b }
```

Solution
```R
source("setup.R")
add <- f
```

Tests
```R
test_that("addition using preloaded works", {
  expect_equal(add(1, 1), 2)
})
```

### Timeout
12 seconds
### Packages
None
### Services
None