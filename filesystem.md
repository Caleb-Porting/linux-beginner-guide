# Step 1: Navigating the Filesystem

**Previous:** [README.md](README.md)

## Overview
This section teaches how to move through directories and understand the Linux filesystem structure.

## Commands
- `pwd` - Print working directory
- `ls` - List directory contents
- `cd <directory>` - Change directory
- `tree` - Show directory structure (may need installation)

## Example
```
$ pwd
/home/user
$ ls
Documents  Downloads Music
$ cd Documents
$ ls
report.txt notes.txt
```
## Explanation
In this example the user first inputs `pwd` and the system outputs the address of the current directory.\
The user then inputs `ls` which results in a list of everything in the curect directory.\
The command `cd Documents` takes the user into the Documents directory.\
The next `ls` returns a list of all of the files in the Documents directory. 

---
**Next:** [Step 2: File Management](file_management.md)