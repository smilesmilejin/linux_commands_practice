# Intro to Command Line


https://github.com/Ada-Developers-Academy/core-unit-1/blob/main/intro-to-dev-environment/intro-to-command-line.md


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