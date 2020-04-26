### A note on reflection

Since Java 9 [new security features are added to prevent cross-module reflection access](https://stackoverflow.com/a/50259167). Typical katas that revolves around reflection usage will cause an unsuppressible warning to be issued:

```
WARNING: An illegal reflective access operation has occurred
WARNING: Illegal reflective access by UserClass (file:/home/codewarrior/java/classes/) to field java.lang.reflect.Field.modifiers
WARNING: Please consider reporting this to the maintainers of UserClass
WARNING: Use --illegal-access=warn to enable warnings of further illegal reflective access operations
WARNING: All illegal access operations will be denied in a future release
```

---

The following kata doesn't support Java 11.

1. [Bagels](https://www.codewars.com/kata/54bd6b4c956834c9870001a1/java)
1. [Class Loader Bomb](https://www.codewars.com/kata/5d48eed05d7d3c001e8bc2e3/java)
1. [Count Empty Triangles in the Future](https://www.codewars.com/kata/5c7701fbb9e5260001c6eaec/java)
1. [Count Empty Triangles in the Past](https://www.codewars.com/kata/5c76d04fdee0db3043b3c8f8/java)
1. [Count Empty Triangles in the Present](https://www.codewars.com/kata/5c76ff740ff3cc0001fd21ea/java)
1. ~~[Where's the field?](https://www.codewars.com/kata/55dfb7be3a3603f32100005a/java)~~ _Should be **retired**_

---

Lombok is no longer supported and these are planned to be retired when we deprecate Java 8.

1. [Lombok Builder.](https://www.codewars.com/kata/5a04863f06d5b6387c0000a5/java)
1. [Lombok Encapsulation](https://www.codewars.com/kata/5a03295680171ffd7b0000c7/java)