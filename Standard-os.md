### os.chdir()

os.chdir(path)

Change the current working directory to the specified path.

## os.chmod()

os.chmod(path, mode, *, dir_fd=None, follow_symlinks=True)

Change the access permissions of a file.

## os.chown()

os.chown(path, uid, gid, *, dir_fd=None, follow_symlinks=True)

Change the owner and group id of path to the numeric uid and gid.

## os.listdir()

os.listdir(path=None)

Return a list containing the names of the files in the directory.

## os.makedirs()

os.makedirs(name, mode=511, exist_ok=False)

makedirs(name [, mode=0o777][, exist_ok=False])

Super-mkdir; create a leaf directory and all intermediate ones.  

Works like mkdir, except that any intermediate path segment (not just the rightmost) will be created if it does not exist. 

If the target directory already exists, raise an OSError if exist_ok is False. 

Otherwise no exception is raised.  This is recursive.










