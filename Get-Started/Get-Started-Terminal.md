### Welcome to terminal!

Terminal, command line, is the interface used to connect to the server and run programs. Knowing how to use terminal is necessary to develop backend.

You should either have PuTTY or Terminal, a program with SSH server capabilities.

In this article:  
* [SSH](#ssh) - Connect to the server via SSH
* [Navigation](#navigation) - Navigate to development directories
* [Scripts](#scripts) - Execute scripts
* [Other](#other) - Other useful commands

---

**WARNING** Mostly everything in terminal is case-sensitive!

### SSH
You can connect to the server with the `ssh` command:
````bash  
$ ssh -p [port] [hostname]@[hostIP]
````  
If successful you will be in the home directory for the user

### Navigation  
There are certain commands you should be familiar with: 
* [pwd](#pwd) - Return's working directory
* [cd](#cd) - Change the current directory
* [ls](#ls) - List directory contents

#### pwd  
Return's working directory; shows you where you are:
````bash
$ pwd
````

#### cd
Change the current directory:
````bash
$ cd [dir]
````
To move up a directory:
````bash
$ cd ..
````
To move into a directory called `dir`:
````bash
$ cd dir
````
##### Tip
You can use `cd` in many combinations as:
````bash
$ cd ../../dir1/dir2
````

#### ls
You can use `ls` to see files and directory in your current directory:
````bash
$ ls 
````
##### Tip
To see more information such as: hidden directors `.dir`, permissions, and in a list with color use options:
````bash
$ ls -laG
````
* l - Option: ls present in a list
* a - Option: ls shows more/all information
* G - Option: ls returns with a color scheme

### Scripts
You can use theses commands once in the correct directory:  
* [python](#python) - Python interpreter, running python scripts
* [nano](#nano) - Another editor that can be used in the command line

### Other (in progress)
Some other commands that will help you:  
* [man](#man) - Display manual for command
* [rm](#rm) - Remove a file...
* [ls](#ls) - List directory contents
