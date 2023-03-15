The `enum` keyword allows you to construct a type whose values can be one of any number of variants.

```typescript
enum Result {
    Good,
    Bad
}
```

A value can be declared to be of a particular variant with this syntax:

```typescript
const myResult = Result::Good;
```

Enums can be compared for equality with the `==` operator:

```typescript
if (kind == FooKind::Baz) {
    // ...snip...
}
```

### Sum Types
Enum variants can be typed to contain data:

```typescript
enum OptionalNumber {
    Some(Number),
    None
}

const maybeNumber = Some(7);
```

You can learn more about destructuring these enums to access the data within in the [[Pattern Matching]] article.