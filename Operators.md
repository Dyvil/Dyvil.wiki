Through **Operators**, Dyvil provides a way to 1. override existing operators and 2. define new operators. In Dyvil, there is no clear distinction between an alphanumerical identifier such as `fooBar123` and an operator with symbols, for example `+`, `+:-` or `*\*`. That means one could easily name a method with an operator name without any problems, as shown below

```scala
infix int +-(int i, int j) = i + -j
1 +- 2 // -1
```

To be JVM-compatible, these names have to be replaced by the compiler according to the following table

| Symbol | Replacement |
|--------|-------------|
| +      | $plus       |
| -      | $plus       |
| +      | $plus       |