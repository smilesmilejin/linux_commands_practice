# Intro to Command Line


https://github.com/Ada-Developers-Academy/core-unit-1/blob/main/intro-to-dev-environment/intro-to-command-line.md

https://alyssahursh.com/docs/linux-basics.html


For each of the following linux commands, review their entry in the linux manual by running
```
man <command>
```

Example:
```
man pwd
```

Print the path of the current working directory:
```
pwd
```
List the visible files and folders that are inside of the current directory.
This command does not list hidden files or folders
```
ls
```
List all the files and folders inside of the current directory
This includes HIDDEN files
Lists almost all — like ls -a, but hides:
. and ..
```
ls -A
```
Lists all entries, including:
. → the current directory
.. → the parent directory
Hidden files and folders
```
ls -a
```


```
ls
ls -a
ls -l
ls -la
ls -lh
ls -lt
ls -alth
ls -althp
```

Change the working directory to the given path. 
```
cd <some_folder>
```

Example:
cd downloads/vim_practice


Change the working directory to "the parent folder of the current directory."
```
cd ..
```

Change the working directory to the home directory
```
cd ~
```


"Root directory" is the nickname of the top-most folder that exists on the computer. This folder can contain folders important to the whole system, including folders and files and programs needed to start, sleep, or run a computer. 

We can always navigate to the root directory with:
```
$ cd /
```


# Working with Files and Folders in the File System

Creates a new folder with the given path and folder name.

```
mkdir <new-folder-name>
```

Creates a new file with the given path and file name. 
```
touch new_file.py
```

Commands for Deleting Files and Folders:
```
rm -rf <folder-name>
```

Deletes the file:
```
rm some_file.py
```


# Using the Command Line to Execute Code
Entering python3 into the command line without adding any arguments will open the interpreter directly in the command line.
```
python3
```
To exit the command line interpreter, we can type one of the following options:

```
quit()
```
```
exit()
```
```
ctrl + d
```

To run a Python program stored within a file,
```
$ python3 some_file.py
```

# Other Commands

Prints the manual for any Unix command
```
man <some-command>
```


Renmae a file:
```
mv old_name.txt new_name.txt
```

Example:
```
mv linux_commands_practice.md ~/downloads/linux_commands_practice
```

Moves the source file or directory to the destination file or directory.
```
mv source destination
```


Reads the data in the given file and prints the content as output in the terminal

```
cat <file>
```


Prints the string passed in to the console
```
echo some_string
```

Example:
echo Hello, world!

Use this command if you want to search for a term within a file.
Prints out any lines in some_file containing some_string

```
grep some_string some_file
```

Example:
```
grep Hello linux_commands_practice.md
```

Copy a file:
```
cp file1.txt file2.txt
```


ssh stands for Secure Shell.

Basic ssh command:
```
ssh username@hostname
```

Example
```
ssh alice@192.168.1.10
```


If you’re using a custom port (not 22), use -p:
```
ssh -p 2222 user@host
```


Specify a different port (not 22)
```
-p
```

Use a private key file for authentication
```
-i
```

Verbose output — debug connection
```
-v
```


Enable X11 GUI forwarding (Linux GUI apps)
```
-X or -Y
```


It tells you the full path of the executable that runs when you type command_name.

```
which python3
```

That tells you the exact location of the python3 executable on your Mac, installed via Homebrew.

Change Mode, It changes the permissions of a file or directory.
Permissions basics:
Each file/directory has permissions for 3 groups:
Group	Meaning
User (u)	The file owner
Group (g)	Users in the file’s group
Others (o)	Everyone else


Permissions control:
r = read
w = write
x = execute

```
chmod [options] mode file
```

Example:
Adds execute permission (+x) for the user (u).
```
chmod u+x script.sh
```


chown stands for change owner.
It changes the owner and optionally the group of a file or directory.


```
chown [options] new_owner[:new_group] file
```


Change Owner
```
chown alice file.txt
```

Now alice owns file.txt.
Change owner and group:
```
chown alice:staff file.txt
```

alice owns the file, group is changed to staff.


```

cd — "Change directory"
cp — "Copy" — copy a file to a second location
mv — "Move" — move a file to a new location
rm — "Remove" — use the -r flag to remove recursively; use the -f flag to remove with force
pwd — "Present working directory" — print the path of the current directory
cat — "Concatenate" — print a file to the screen without opening it
ls — "List" the contents of a directory
touch — Create a file
mkdir — "Make directory" — use the -p flag to also create any intermediate directories if required
which — Locate a program file in your PATH
grep — Search for a specific file pattern in a file or directory
ssh — "Secure shell" — log into a remote machine
chmod — "Change file mode" — change the "file mode bits" of a file
chown — "Change owner" — change the file ownder and file "group"
man — "Manual" — open the manual for a given command
```