## wiles
```
mut i = 0;
wiles (i < 3) {
    print(i);
    i = i + 1;
}
```
The `wiles` loop is Nala's narcissistic answer to what is usually termed `while` in other languages.

## for .. in

## Iterating Arrays

Arrays can be looped over with `for .. in` syntax:

```
const nums = [5, 4, 2, 8];

for num in nums {
    print(num);
}
```

## Breaking Loops and Iterations
You can break out of (and return a value from) a `wiles` or `for` loop early with this syntax:

```
wiles (true) {
    break(1);
}
```

Because this enables the `wiles` loop to return values of multiple types (one of which is `Void`), 
the evaluated value of the `wiles` block cannot be captured and assigned. Instead, this feature
should be used to return from any parent block.