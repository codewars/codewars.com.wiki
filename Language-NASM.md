### Status

Beta

### Versions

2.11

Submitted code is assembled with `nasm -f elf64`.

### Test Frameworks

[Criterion](https://criterion.readthedocs.io/en/master/)

```nasm
section .text
global add
add:            ; int add(int a, int b)
  mov eax, edi  ; result = a
  add eax, esi  ; result += b
  ret           ; return result
```
```c
#include <criterion/criterion.h>
int add(int, int);
Test(add_test, should_add_integers) {
  cr_assert_eq(2, add(1, 1));
}
```

### Timeout
12 seconds

### Packages
None

### Services
None