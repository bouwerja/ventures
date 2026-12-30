>Notes taken from learning resources.

## 1. Opening a terminal

Typing "terminal", "command", "prompt" or "shell" in the main menu search file with give you the *terminal*.

Most linux systems use the default keyboard shortcut `Ctrl-Alt-T` to launch the *terminal*.

### 1.1 **`pwd`**

Typing `pwd` into the terminal and pressing enter should yield something like `/home/YOUR_USERNAME`.

`pwd` -> 'print working directory'
All `pwd` does is print out the shell's current working directory.
The shell has a notion of a default location in which any file operations will take place (working directory).
Doing any operation the shell will assume you want to do it in the current working directory.

> You can change the current working directory with the `cd` command
> Typing `cd` on its own is a quick shortcut to get back to your home directory

```bash
# Go to root directory
cd /

# Move into the "home" directory
cd home
pwd

# Go back to previous folder
cd ..
pwd

# Move more than one level back with cd
cd home/user/Documents
pwd

cd ../../..
pwd

# Use "~" to as absolute from home directory
pwd
cd ~/Desktop
pwd
```

Any path that starts with a forward slash is an **absolute** path. 
You can think of it as saying "switch to the root directory, then follow the route from there".

---

## 2. Creating folders and files
