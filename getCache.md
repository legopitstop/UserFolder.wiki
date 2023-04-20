Returns the root [Cache](./Cache). If not defined it will create a cache

## Example code:
```py
import UserFolder

# create user
cache = UserFolder.Cache()

# get user
cache2 = UserFolder.getCache()
print(cache2)
```

## Arguments:

| Parameter | Type | Value|
| -- | -- | -- |
| `create` | boolean | If no cache can be found create one. |
