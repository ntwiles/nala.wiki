The `Number` type is used to represent numeric values, either integer or floating point.

## Arithmetic Expressions

Arithmetic expressions can be performed between `Number` types:

```
print(5 + 10 * 2 / 4 - 3);
```

Operations will evaluate in DOMA (Delimiter, Order, Multiplicatives, Additives) order, though at present only the following arithmetic operators are implemented (`+`, `-`, `*`, `/`) and delimiter grouping is not yet supported.

## Builtins

### floor(Number)

You can round any Num down to the nearest integer with this syntax:

```
const decimal = 6.7;
const floored = floor(decimal);
```