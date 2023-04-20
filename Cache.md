Cache any file.

## Example code:

```py
cache = UserFolder.Cache()
cache.add_file('example1.png')

file = cache.get_file('example1.png')
print(file)

img = Image.open(file)
img.show()
```

## Arguments:

| Parameter | Type | Value|
| -- | -- | -- |
| `id` | string |The cache id. The default will be an integer starting from `0` and increases for each Cache instance.|
| `user` | [User](./User) | The userfolder to dump all cache files. |
| `root_path` | string | The main path to remove from file paths. by default, this is the user's path. "C:/Users/YOUR_NAME/" |

## Methods:

```py
User.exists(*path)
User.key(*path)
User.add_file(*path, rewrite)
User.add_directory(*path, rewrite)
User.remove_file(*path)
User.get_file(*path)
```
