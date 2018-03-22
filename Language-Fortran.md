### Status
Unreleased

### Versions
Fortran 95

### Test Frameworks

[CW2](https://github.com/DonaldKellett/fortran-kata/blob/master/documentation/fortran.md)

```fortran
module Solution
  implicit none
contains
  function add(a, b)result(c)
    integer(kind=4)::a
    integer(kind=4)::b
    integer(kind=4)::c
    c = a + b
  end function
end module
```

```fortran
program TestCases
  use CW2
  use Solution
  implicit none
  call assertEquals(add(1, 1), 2)
end program
```

Module names can be anything valid. Preloaded can be used to add another module.

Using `describe` and `it`:
```fortran
program TestCases
  use CW2
  use Solution
  implicit none
  call describe("add")
    call it("adds integers")
      call assertEquals(add(1, 1), 2)
    call endContext()
  call endContext()
end program
```


### Timeout
12 seconds

### Packages
None

### Services
None
