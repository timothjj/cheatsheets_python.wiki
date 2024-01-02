EXAMPLE: [Documents/KM/dedup_directory_by_md5.ipynb](Documents/KM/dedup_directory_by_md5.ipynb)

`#Get the size of the directory before deduping using subprocess`

`def du(path):`

`    """disk usage in human readable format (e.g. '2,1GB')"""`

`    return subprocess.check_output(['du','-sh', path]).split()[0].decode('utf-8')`