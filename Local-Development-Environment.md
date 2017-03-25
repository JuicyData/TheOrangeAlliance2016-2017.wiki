Setting up a local development environment is an important step to start developing. This page will outline how to set up the minimalistic development environment for The Orange Alliance. Supported development platforms are: HTML, CSS, and Python.

## OS X

Programs to install:
* [Python](#python)
* [PyMongo](#pymongo) (a driver for python)
* [Github Desktop](#github)
* [Sublime](#sublime) (or any editor you prefer)


### Python

### PyMongo

### Github Desktop

### Sublime



### Commands
* [SSH](#ssh) - Connect to the server via SSH
* [Navigation](#navigation) - Navigate to development directories
* [Scripts](#scripts) - Execute scripts
* [Other](#other) - Other useful commands
---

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
You can use theses commands once in the correct directory:  
* [python](#python) - Python interpreter, running python scripts

#### python
Use the `python` command to run a python script:
````bash
$ python [python_script]
````
**Advice:** Stuck in your python? use Control-C to interrupt the script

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
`/developer/TheOrangeAlliance/python`  
#### Frontend (HTML, CSS, AJAX, PHP):  
`/var/www/html`  
I have only been to that directory once: when getting the `pwd` for it to paste here  
**Advice:** `/` at the beginning means root directory, the directory that holds all other directories  