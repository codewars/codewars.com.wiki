### Status

Unreleased

### Versions
6.0.0

### Test Frameworks
[Pester](https://github.com/pester/Pester)

```powershell
function Add-Numbers($a, $b) {
    return $a + $b
}
```
```powershell
Describe "Add-Numbers" {
    It "adds positive numbers" {
        Add-Numbers 1 1 | Should Be 2
    }
}
```

### Timeout
12 seconds

### Packages
None

### Services
None
