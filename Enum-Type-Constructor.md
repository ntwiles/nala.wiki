The `enum` keyword allows you to construct a type whose values can be one of any number of variants.

```
enum Result {
    Good,
    Bad
}
```

A value can be declared to be of a particular variant with this syntax:

```
const myResult = Result::Good;
```

Enums can be compared for equality with the `==` operator:

```
if (kind == FooKind::Baz) {
    ...snip...
}
```
