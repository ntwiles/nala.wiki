## Declaration and Assignment
### Constants

Constant variables can be declared with the following syntax:

```
const foo = 7;
print(foo);
```

As with the above example, a trailing semicolon is required after both statements.

Values declared with the `const` keyword are immutable (though further clarification to this may be needed when objects are implemented).

### Mutables

Mutable variables are declared similarly:

```
mut foo = 7;
print(foo);
foo = 8;
print(foo);
```

Both mutable and immutable variables must be initialized with value. The following is not valid nala:

```
mut foo;
foo = 7;
```
### Scope

Lexical scope works as it does in most languages and should be intuitive. Blocks create new scopes in which local bindings can be created The following will throw a runtime error at execution of the last line:

```
if (true) {
    const foo = 'bar';
}

print(foo);
```

### Shadowing

Identifiers can be 'shadowed' in lower scopes by re-using names. The following is valid and will print first `hello`, then `world`:

```
const foo = 'world';

if (true) {
    const foo = 'hello';
    print(foo);
}

print(foo);
```

## Expressions

Everything is an expression in Nala, including "statements" like assignment operations. Some expressions resolve 
to the `Void` type though, which cannot be assigned.

## Looping

In order to loop conditionally, use the following syntax:

```
mut i = 0;
wiles (i < 3) {
    print(i);
    i = i + 1;
}
```