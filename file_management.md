# Step 2: File Management

**Previous:** [Step 1: Navigating the Filesystem](filesystem.md)

## Overview
Learn how to manage all of your files on your Linux system.

## Commands
- `touch <filename>` - Create a new file
- `mkdir <dirname>` - Create a new directory to hold files
- `cp <source> <destination>` - Copy a file or directory
- `mv <source> <destination>` - Move or rename a file or directory
- `rm <filename>` - Remove/delete a file
- `rm -r <dirname>` - Remove a directory recursively

## Example
```
$ mkdir Projects
$ cd Projects
$ touch app.py
$ ls
app.py
$ mv app.py main.py
$ ls
main.py
```
## Explanation
The first command `mkdir Projects` creates a new directory named projects.\
The user moves into Projects with `cd Projects`\
Then `touch app.py` creates a python file named app.py in the curect directory.\
The command `ls` returns the name of the newly created file.\
`mv app.py main.py` renames the file app.py into main.py.\
We see that the file is correctly changed and there is no longer an app.py.

---
**Next:** [Step 3: Permissions](permissions.md)