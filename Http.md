Allows users to make blocking web requests. 

NOTE: This feature is not yet completed.

```Func<HttpOptions, HttpResult>```

### Overview
- HttpOptions:
    ```
    {
        body: Unknown,
        method: String, 
        url: String,
    }
    ```

### Returns
```
{
    statusCode: String,
    body: Unknown
}
```

### Examples:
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