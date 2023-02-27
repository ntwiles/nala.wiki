
### Overview

```Func<HttpOptions, HttpResult>```

Allows users to make blocking web requests. 

NOTE: This feature is not yet completed.

### Parameters
- `options: HttpOptions`
    ```
    struct HttpOptions {
        body: Unknown,
        method: String, 
        url: String,
    }
    ```

### Return Value
```
struct HttpResult {
    statusCode: String,
    body: Unknown
}
```

### Examples
```
struct User {
    name: String,
}

struct Result {
    statusCode: String,
    body: Array<User>,
}

const result = http({
    method: 'GET',
    url: 'https://some-website.com/users',
});

func printUserInfo(user: User) {
    print(user.name);
}

for house in result.body {
    printUserInfo(house);
}