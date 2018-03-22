### Status

Unreleased

### Versions
0.6.0

### Test Frameworks
[FactCheck](https://github.com/JuliaArchive/FactCheck.jl)

```julia
module Adder
  export add
  function add(a, b)
    a + b
  end
end
```
```julia
using FactCheck

facts("add") do
  @fact Adder.add(1, 1) --> 2
end
```

### Timeout
12 seconds

### Packages
None

### Services
None