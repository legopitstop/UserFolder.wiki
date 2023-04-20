Returns the root [sessionStorage](./sessionStorage). If not defined it will create a session storage

## Example code:
```py
import UserFolder

# create user
store = UserFolder.sessionStorage()

# get user
store2 = UserFolder.getSessionStorage()
print(store)
```

## Arguments:

| Parameter | Type | Value|
| -- | -- | -- |
| `create` | boolean | If no session storage can be found create one. |
