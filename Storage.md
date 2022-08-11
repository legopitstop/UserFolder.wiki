Create a file to store key/value pairs.

## Example Code:

```py
user = User('com.author.example_name')
store = Storage(user, 'store.yaml')

store.setItem('version', '1.0.0')

version = store.getItem('version')
print(version)
```

## Arguments:

|argument|value|
|--|--|
|user|The [User](./User) class for the storage.|
|filename|The name of the file to store all values.|

## Methods:

```py
Storage.getItem(key=new_key)
Storage.setItem(key=new_key, value=new_value)
Storage.removeItem(key=new_key)
Storage.clear()
Storage.key(index=new_index)
Storage.exists(key=new_key)
Storage.show()
```