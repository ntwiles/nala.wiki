### Overview
Do nothing with the argument provided and return `Void`.

### Parameters
- `_: Any`

### Return Value
`Void`

### Examples

```
func functionWithSideEffects(): String {
   doSideEffects();
   'Value we do not need';
}

// This function will return the value: 'Value we do not need'.
func exampleA(): String {
   functionWithSideEffects();
   8;
}

// This function will return the value: 8.
func exampleB(): Number {
   void(functionWithSideEffects());
   8;
}

print(exampleA());
print(exampleB());
```