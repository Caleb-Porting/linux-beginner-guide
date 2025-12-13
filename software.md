# Step 4: Software

**Previous:** [Step 3: Permissions](permissions.md)

## Overview
Package managers allow you to install, update, and remove software in the command line

## Commands
- `sudo apt update` - Update package lists
- `sudo apt upgrade` - Upgrade installed packages
- `sudo apt install <package>` - Install software
- `sudo apt remove <package>` - Remove software

these commands are for Ubuntu and Debian, other Linux distributions have different package managers

## Example
```
$ sudo apt update
$ sudo apt install htop
$ htop
```

## Explanation
The user first updates the lists of available packages.\
Then the user installs the software htop on their system.\
The command `htop` runs the software

---
**Next:** [Step 5: Useful Commands](useful_commands.md)