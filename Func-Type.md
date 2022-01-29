Functions are declared and invoked in this way:

```
func add(a: Number, b: Number) {
    a + b;
}

const result = add(3, 9);
```

Functions return the [[Void|Void Type]] type by default, or otherwise will return the resolved value of the first expression 
which does not resolve to type [[Void|Void Type]].