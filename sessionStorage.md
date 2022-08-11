Similar to [localStorage](./localStorage) but gets cleared entrytime the program starts. Sub-class of [Storage](./Storage). Saves the file in `.session/UUID.yaml` in the user folder.

## Example Code:

```py
user = User('com.author.example_name')
session = sessionStorage(user)

session.setItem('version', '1.0.0')

version = session.getItem('version')
print(version)
```

## Arguments:

|argument|value|
|--|--|
|user|The [User](./User) class for the session storage|

## Methods:

```py
sessionStorage.getItem(key=new_key)
sessionStorage.setItem(key=new_key, value=new_value)
sessionStorage.removeItem(key=new_key)
sessionStorage.clear()
sessionStorage.key(index=new_index)
sessionStorage.exists(key=new_key)
sessionStorage.show()
```
