


EXAMPLE: [Documents/KM/dedup_directory_by_md5.ipynb](Documents/KM/dedup_directory_by_md5.ipynb)

`def hashfile(filename):`

`   with open(filename, 'rb') as f:`

`      hasher = hashlib.md5()`

`      while True:`

`         data = f.read()`

`         if not data:`

`            break`

`         hasher.update(data)`

`      return hasher.hexdigest()`

`hash_dict = {}`

`for path in paths:`

`    hash = hashfile(path)`

`    hash_dict[path] = hash `


EXAMPLE: [Documents/KM/dedup_directory_by_md5.ipynb](Documents/KM/dedup_directory_by_md5.ipynb)






