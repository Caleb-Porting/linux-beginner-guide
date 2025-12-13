# Step 3: Permissions

**Previous:** [Step 2: File Management](file_management.md)

## Overview
Permissions are how Linux controls who can read, write, or execute a file.



## Commands
- `ls -l <filename>` - Show permissions of a file
- `chmod` - Change permissions
- `chown` - Change file ownership


## Example
```
$ ls -l main.py
-rw-r--r-- 1 user user 0 Dec 12 20:00 main.py
$ chmod u+x main.py
$ ls -l main.py
-rwxr--r-- 1 user user 0 Dec 12 20:00 main.py
```


## Explanation
The example shows the user asking the system to list the permissions of main.py with `ls -l main.py`.\

The output begins with letters and dashes representing the permissions of the file.\

The first set of three characters after the file type is `rw-` This shows that the 
user owner of the file has read and write permission but not execute permission.\

The second set of three characters applies to the group owner of the file.\

The third set is essentially for everyone else.\

Next you can see the user owner and group owner, in this case `user user`\

The next command made by the user `chmod u+x` adds the execute permission to the user for the file as seen in the updated permissions list output `-rwxr--r--`

---

**Next:** [Step 4: Software](software.md)