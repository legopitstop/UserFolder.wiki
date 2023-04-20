Returns the root [Config](./Config). If not defined it will create a config

## Example code:
```py
import UserFolder

# create config
config = UserFolder.Config()

# get config
config2 = UserFolder.getConfig()
print(config2)
```

## Arguments:

| Parameter | Type | Value|
| -- | -- | -- |
| `create` | boolean | If no config can be found create one. |
