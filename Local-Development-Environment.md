Setting up a local development environment is an important step to start developing. This page will outline how to set up the minimalistic development environment for The Orange Alliance. Supported development platforms are: HTML, CSS, and Python.

## macOS

Programs to install:
* [Python](#python)
* [PyMongo](#pymongo) (a driver for python)
* [Github Desktop](#github)
* [Sublime](#sublime) (or any editor you prefer)

### Python
Guess what? Most macOS has python preinstalled! Meaning you don't need to install python! 

To check if you do have python and the correct version open terminal and use this command
````bash
$ python --version
````
If you have version 2.7 and above you are fine!

### PyMongo
Once you have python you have to install a driver to connect to MongoDB, the data base we use. Run this command to install pymongo.
````bash
$ python -m easy_install pymongo
````

### Github
Yay now you have all the programs you need to develop! All you need next are the tools to develop; Github Desktop is an easy way to pull, commit, and push code you change.

[Github Desktop Download Page](https://help.github.com/desktop/guides/getting-started/installing-github-desktop/)

Once installed go to the [repository](/TheOrangeAllianceNet/TheOrangeAlliance) and go to 'clone or download' then click desktop to open it in GitHub Desktop. 

![Imagine a picture showing you what you want to see.](/TheOrangeAllianceNet/TheOrangeAlliance/wiki/Clone-Or-Download.png)

**If you are a cool cat** you can just use [git](https://www.codecademy.com/learn/learn-git) in terminal. Or you can use [Source Tree](https://www.sourcetreeapp.com) which is a more complex GitHub Desktop.

### Sublime
This is the editor of my preference, it makes things colorful.

[Sublime Download page](https://www.sublimetext.com/3)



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