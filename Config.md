General config file for the program settings. Saves the file as `.cfg` in the user folder.

## Example Code:

```py
user = User('com.author.example_name')
default = Config(user)

# fallback values
default.setItem('version', '1.0.0')
default.setItem('imissing', 'Hello World')

# set config value
config = default.section('config')
config.setItem('version', '2.3.0')

# Get
print(config.getItem('version'))
print(config.getItem('imissing'))

>> 2.3.0
>> Hello World
```

## Arguments:

|argument|value|
|--|--|
|user|The [User](./User) class for the config|
|section|The configs section. default value; DEFAULT|

## Methods:

```py
Config.section(name=new_name)
Config.setItem(key=new_key, value=new_value)
Config.getItem(key=new_key)
Config.removeItem(key=new_key)
```
