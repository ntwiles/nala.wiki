Pattern matching can be used to switch over [[enum|Enum-Types]] variants using the `match` keyword.

```typescript
const maybeMessage = Option::Some('hello world');

match (maybeMessage ) {
    Option::Some(message) => { print('Message found: ' + message); } 
    Option::None => { print('No message.'); }
}
```

Enum values containing data can be destructured using this syntax to access the values within.