### os.chdir()

os.chdir(path)

Change the current working directory to the specified path.

### os.chmod()

os.chmod(path, mode, *, dir_fd=None, follow_symlinks=True)

Change the access permissions of a file.

### os.chown()

os.chown(path, uid, gid, *, dir_fd=None, follow_symlinks=True)

Change the owner and group id of path to the numeric uid and gid.

### os.listdir()

os.listdir(path=None)

Return a list containing the names of the files in the directory.

### os.makedirs()

os.makedirs(name, mode=511, exist_ok=False)

makedirs(name [, mode=0o777][, exist_ok=False])

Super-mkdir; create a leaf directory and all intermediate ones.  

Works like mkdir, except that any intermediate path segment (not just the rightmost) will be created if it does not exist. 

If the target directory already exists, raise an OSError if exist_ok is False. 

Otherwise no exception is raised.  This is recursive.

### os.mkdir()

os.mkdir(path, mode=511, *, dir_fd=None)

Create a directory.

### os.remove()

os.remove(path, *, dir_fd=None)

Remove a file (same as unlink()).

### os.removedirs()

os.removedirs(name)
Docstring:
removedirs(name)

Super-rmdir; remove a leaf directory and all empty intermediate ones.
  
Works like rmdir except that, if the leaf directory is successfully removed, directories corresponding to rightmost path segments will be pruned away until either the whole path is consumed or an error occurs.  

Errors during this latter phase are ignored -- they generally mean that a directory was not empty.

### os.rename()

os.rename(src, dst, *, src_dir_fd=None, dst_dir_fd=None)

Rename a file or directory.

If either src_dir_fd or dst_dir_fd is not None, 

it should be a file descriptor open to a directory, 

and the respective path string (src or dst) should be relative; 

the path will then be relative to that directory.

src_dir_fd and dst_dir_fd, may not be implemented on your platform.

If they are unavailable, using them will raise a NotImplementedError.

### os.renames()

os.renames(old, new)

renames(old, new)

Super-rename; create directories as necessary and delete any left empty.  

Works like rename, except creation of any intermediate directories needed to make the new pathname good is attempted first.  

After the rename, directories corresponding to rightmost path segments of the old name will be pruned until either the whole path is consumed or a nonempty directory is found.

### os.replace()

os.replace(src, dst, *, src_dir_fd=None, dst_dir_fd=None)

Rename a file or directory, overwriting the destination.

If either src_dir_fd or dst_dir_fd is not None, it should be a file descriptor open to a directory, and the respective path string (src or dst) should be relative; the path will then be relative to that directory.

src_dir_fd and dst_dir_fd, may not be implemented on your platform.

If they are unavailable, using them will raise a NotImplementedError.

### os.rmdir()

os.rmdir(path, *, dir_fd=None)

Remove a directory.

If dir_fd is not None, it should be a file descriptor open to a directory,

and path should be relative; path will then be relative to that directory.

dir_fd may not be implemented on your platform.

If it is unavailable, using it will raise a NotImplementedError.

### os.walk()

os.walk(top, topdown=True, onerror=None, followlinks=False)

Directory tree generator.

For each directory in the directory tree rooted at top (including top itself, but excluding '.' and '..'), yields a 3-tuple

dirpath, dirnames, filenames

dirpath is a string, the path to the directory.  

dirnames is a list of the names of the subdirectories in dirpath (excluding '.' and '..').

filenames is a list of the names of the non-directory files in dirpath.

Example from [Documents/KM/dedup_directory_by_md5.ipynb](Documents/KM/dedup_directory_by_md5.ipynb)

`# Create a list of every path in the directory`

`paths = []`

`for dirpath, dirnames, filenames in os.walk(directory):`

`    for filename in filenames:`

`        paths.append(os.path.join(root, filename))`

Example from [Documents/KM/dedup_directory_by_md5.ipynb](Documents/KM/dedup_directory_by_md5.ipynb)

`# Move duplicate files to folder for shredding using shutil and random (to deal with duplicate file names)`

`shredder = "/Users/timjackson/Documents/shredder"`

`for i in range(len(values)):`

`    try:`

`        if os.path.isfile(values[i]):`

`            shutil.move(values[i], shredder)`

`        else:`

`            number = str(int(random.random()*100000000000000000))`

`            renamed = os.rename(values[i], (values[i]+number))`

`            shutil.move(renamed, shredder)`

`    except:`

`        pass`



EOF





