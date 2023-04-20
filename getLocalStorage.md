Returns the root [localStorage](./localStorage). If not defined it will create a local storage

## Example code:
```py
import UserFolder

# create user
store = UserFolder.localStorage()

# get user
store2 = UserFolder.getLocalStorage()
print(store2)
```

## Arguments:

| Parameter | Type | Value|
| -- | -- | -- |
| `create` | boolean | If no local storage can be found create one. |
