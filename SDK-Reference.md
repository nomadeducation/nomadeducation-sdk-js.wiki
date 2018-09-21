## Authentication
### `me()` - retrieve your own user infos
```js
const ownUser = await client.me();
// result
{
    id: "676a14fc-5b67-4462-a1e5-dd4e3208b593",
    first_name: "Nomad",
    last_name: "Education",
    username: "d00d",
    email: "nomad+edu@example.com",
    created_at: "2018-09-14T07:33:45.903Z",
    updated_at: "2018-09-14T07:33:45.903Z"
}
```

### `logout()` - log out of the system
```js
const isLoggedOut = await client.logout();
```

## Users
### `metadata()` - fetch the current users count
```js
const md = await client.user.metadata();
// result
{
    count: 1337
}
```

### `exists(id: String)` - check if the a user exists
```js
const doesExists = await client.user.exists("2a7d6c16-c7c3-49ce-a863-c5524df7fddd");
```

### `create({email: String, password: String})` - create a new user
```js
const newUser = await client.user.create({email: "joe@example.com", password: "secret"});
// result
{
    id: "676a14fc-5b67-4462-a1e5-dd4e3208b593",
    first_name: "",
    last_name: "",
    username: "joe@example.com",
    email: "joe@example.com",
    created_at: "2018-09-14T07:33:45.903Z",
    updated_at: "2018-09-14T07:33:45.903Z"
}
```

### `get(id: String)` - fetch infos about a user
```js
const md = await client.user.get("2a7d6c16-c7c3-49ce-a863-c5524df7fddd");
// result
{
    id: "2a7d6c16-c7c3-49ce-a863-c5524df7fddd",
    first_name: "jack",
    last_name: "sparrow",
    username: "jacky",
    email: "jack@black-pearl.com",
    created_at: "2018-09-14T07:33:45.903Z",
    updated_at: "2018-09-14T07:33:45.903Z"
}
```

### `list(offset = 0, limit = 100)` - fetch a user listing
```js
const users = await client.user.list(42, 1);
// result
[
    {
        id: "f3303a59-4fd3-49fa-b242-89e0caba6c9d",
        first_name: "",
        last_name: "",
        username: "okkdik@queen.com",
        email: "okkdik@queen.com",
        active: true,
        created_at: "2018-06-28T15:05:13.923Z",
        updated_at: "2018-06-28T15:05:13.923Z",
        disabled_at: null
    }
]
```

### `update(user: Object)` - allow to update the user infos
```js
const isUpdated = await client.user.update({
    id: "f3303a59-4fd3-49fa-b242-89e0caba6c9d",
    first_name: "Freddy",
    last_name: "Mercury"
});
```

### `enable(id: String)` - make a user enabled again
```js
const isActivated = await client.user.enable("f3303a59-4fd3-49fa-b242-89e0caba6c9d");
```

### `disable(id: String)` - the user is now inactive
```js
const isDisabled = await client.user.disable("f3303a59-4fd3-49fa-b242-89e0caba6c9d");
```

### `remove(id: String)` - effectively remove the user from our db
```js
const isRemoved = await client.user.remove("f3303a59-4fd3-49fa-b242-89e0caba6c9d");
```