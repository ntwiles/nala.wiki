Types in Nala come in two forms; reference types and value types.

## Value Types
Most primitive Nala types are value types. This means that their contents are copied by value. In the following example, the value of `a` never changes, and this snippet will output `7`.

```
mut a = 7;
mut b = a;
b = 3;
print(a);
```

## Reference Types
A couple Nala primitive types (namely [[arrays|Array Type]] and [[objects|Object Type]]) are reference types. This means that their contents are copied by reference. In the following example, the value of `a[0]` will be updated to `3`, and this snippet with output `3`.

```
const a = [7, 1, 2, 3];
const b = a;
b[0] = 3;
print(a[0]);
```
