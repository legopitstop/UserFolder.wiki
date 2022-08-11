General storage class. Allows you to store key/values in the user folder. Sub-class of [Storage](./Storage). Saves the file as `localStorage.yaml` in user folder.

## Example Code:

```py
user = User('com.author.example_name')
local = localStorage(user)

local.setItem('version', '1.0.0')

version = local.getItem('version')
print(version)
```

## Arguments:

|argument|value|
|--|--|
|user|The [User](./User) class for the local storage.|

## Methods:

```py
localStorage.getItem(key=new_key)
localStorage.removeItem(key=new_key)
localStorage.clear()
localStorage.key(index=new_index)
localStorage.exists(key=new_key)
localStorage.show()
```