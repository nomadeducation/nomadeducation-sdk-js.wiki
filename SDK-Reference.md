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