Returns the root [User](./User). If not defined it will create a user

## Example code:
```py
import UserFolder

# create user
user = UserFolder.User('com.legopitstop.example')

# get user
user2 = UserFolder.getUser()
print(user2)
```

## Arguments:

| Parameter | Type | Value|
| -- | -- | -- |
| `create` | boolean | If no user can be found create one. |
