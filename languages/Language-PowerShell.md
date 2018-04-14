### Status

Beta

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

Because Pester doesn't provide a way to log extra information (and outputting from the solution interferes with the actual returned value), debugging on Codewars can be difficult. `Write-Host` somewhat works by bypassing Pester. But all of the logs will be shown at the top and not inside each test cases like many of the other languages.

Currently, nested `Context` is not supported.

### Timeout
12 seconds

### Packages
None

### Services
None
