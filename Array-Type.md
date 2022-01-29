## Declaring an Array
Arrays are initialized with the following literal syntax:

```
mut array = [5, 4, 2, 8];
```

Values can be accessed by index with the following syntax:

```
print(array[0]);
```

In order to modify the elements of an array after initialization, the array must be declared as `mut`. The following will error:

```
const array = [1, 8, 3, 4];
array[2] = 2;
```

## Get Array Length

You can get the number of items currently in an array with this syntax:

```
const nums = [5, 4, 2, 8];
const length = len(nums);
```

## Array Slices

You can retrieve a portion of an array with `slice()`. The function takes three args; the first is the input array, the second is the starting index of the slice, and the third is the exclusive ending index.

```
const nums = [5, 4, 2, 8];
const middle = slice(nums, 1, 3);
```