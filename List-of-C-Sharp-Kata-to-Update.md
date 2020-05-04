The following kata needs to fixed to enable C# 7.3/8.0. Any help will be appreciated.

### Preloaded shadowing `System` namespace to disable built-in functions

1. ~~[Basics 07: Calculate Sin(x) - too easy?](https://www.codewars.com/kata/56bc5f83e8936f3d200009ac/csharp)~~ Should be **retired** instead since the sine function ban can be bypassed in all 4 existing languages

---

### `CSharpCodeProvider` and `CodeDomProvider` does not exist anymore

Ref: https://github.com/codewars/codewars-runner-cli/issues/809

Error message:

```
The type name 'CodeDomProvider' could not be found in the namespace 'System.CodeDom.Compiler'. This type has been forwarded to assembly 'System.CodeDom, Version=4.0.3.0, Culture=neutral, PublicKeyToken=cc7b13ffcd2ddd51' Consider adding a reference to that assembly.
```

Looks like `System.CodeDom` assembly needs to be added as a reference.

1. [Graphics 04: Complete Function Grapher (~15 Lines of Code?!)](https://www.codewars.com/kata/56bb0aa60e8b298832000bfa/csharp)
1. [Reflection #2 - Give me all methods](https://www.codewars.com/kata/5770e4a5f7d4d2e0e4000073/csharp)
1. [Reflection #3  - Add the member-results](https://www.codewars.com/kata/57722700c37fc4cc99000033/csharp)
1. [Reflection #4 - Complete-Invoke](https://www.codewars.com/kata/57853f88a1b8d5c4030001de/csharp)
1. [RunTime Compiler](https://www.codewars.com/kata/56b27f35c616d3b889000043/csharp)