### Welcome to terminal!

Terminal, command line, is the interface used to connect to the server and run programs. Knowing how to use terminal is necessary to develop backend.

You should either have PuTTY or Terminal, a program with SSH server capabilities.

### Commands
* [SSH](#ssh) - Connect to the server via SSH
* [Navigation](#navigation) - Navigate to development directories
* [Scripts](#scripts) - Execute scripts
* [Permissions](#permissions) - Permissions
* [Other](#other) - Other useful commands

### Resources
* [Directories](#directories) - Where all the files are located
* [Other](#other) - You really can't figure it out
* [Tutorials](#tutorials) - You know you're awesome when you go beyond this wiki page

---

**WARNING** Mostly everything in terminal is case-sensitive!

### SSH
You can connect to the server with the `ssh` command:
````bash  
$ ssh -p [port] [hostname]@[hostIP]
````  
If successful you will be in the home directory for the user which is `~/.`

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
**Advice:** if you want to go to the home directory, in the case you are lost, do not enter a `dir`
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
You can use these commands once in the correct directory:  
* [python](#python) - Python interpreter, running python scripts

#### python
Use the `python` command to run a python script:
````bash
$ python [python_script]
````
**Advice:** Stuck in your python? use Control-C to interrupt the script

### Permissions
You can use this command to change the read, write, and execute permissions of files and directories:
````bash
$ chmod [permission_values] [file]
````
Refer to this [article](http://www.elated.com/articles/understanding-permissions/) for permission_values; 755 is likely the value you want to use though.

### Other
Some other commands that will help you:  
* [man](#man) - Display manual for command
* [rm](#rm) - Remove a file
* [exit](#exit) - Logs you out of your user

#### man
Display manual for command, you can find help right in terminal:
````bash
$ man [command]
````

#### rm
Removes a file:
````bash
$ rm [file]
````
**WARNING:** Use carefully, files will be completely deleted and unrecoverable; use option `-R` to remove directories.

#### exit
Logs you out of your user, you can use this to exit the user `root` and go back into your own user
````bash
$ exit
````

---

### Directories
There are currently two directories you'll ever need:
#### Backend (Python):  
`/root/TheOrangeAlliance/python`  
#### Frontend (HTML, CSS, AJAX, PHP):  
`/root/TheOrangeAlliance/html`  
I have only been to that directory once: when getting the `pwd` for it to paste here  
**Tip:** `/` at the beginning means root directory, the directory that holds all other directories  

### Cheat Sheet (Backend)
If you're reading this then stop and go back and figure out how to do it; if you are coming back then: Welcome.
1. Run the `ssh` command
2. Go to backend workspace directory: `cd /root/TheOrangeAlliance/python`
3. Check you're in the right directory: `pwd`
4. Use `ls` to find your python script
4. Running your script: `python myPythonScript.py`  
**Disclaimer:** I cannot guess your script name, replace `myPythonScript.py` with whatever your python script is called, this is a case-sensitive command 
5. Stuck in python, do you deserve it? Use Control-C to attempt to interrupt python
6. When you're done do `exit`
7. Go look at some [tutorials](#tutorials)

### Tutorials
I'm glad you are here 🙃   
**Inspiration**: the founders and developers, being high schoolers, knew nothing other than some HTML and used theses resources (and google!) to create all of _The Orange Alliance_.  

[Tutorialspoint](https://www.tutorialspoint.com/index.htm) — MongoDB, Python, PHP, HTML CSS, Command Line (UNIX)  
[Codecademy](https://www.codecademy.com/learn) — PHP, Python, HTML, CSS, Command Line (UNIX), git, JQuery   
[W3schools](https://www.w3schools.com) — HTML, CSS, PHP, AJAX, JQuery   
[Github](https://guides.github.com) — GitHub!!!!  

_By [Michael Leonffu](/MichaelLeonffu) March 26, 2017; Last edited by [Michael Leonffu](/MichaelLeonffu) March 27, 2017_