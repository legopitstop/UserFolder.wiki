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
Cache.exists(*path)
Cache.key(*path)
Cache.add_file(*path, rewrite)
Cache.add_directory(*path, rewrite)
Cache.remove_file(*path)
Cache.get_file(*path)
```
