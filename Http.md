The builtin `http` function allows users to make blocking web requests:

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