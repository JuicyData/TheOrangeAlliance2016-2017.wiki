This article outlines the installation of _The Orange Alliance_ environment on a raspberry pi running Raspbian.

### Environment:
* [SSH](#ssh) - Connect to your computer/server
* [Update](#update) - Updates and Upgrades Raspbian 
* [Apache2](#apache2) - HTML server
* [PHP](#php) - PHP and PHPxApache2 driver; allows Apache2 to communicate to Data Base (for AJAX)
* [PHPxMongoDB](#phpxmongodb) - PHPxMongoDB driver, php to communicate to MongoDB server (for AJAX)

### The Orange Alliance:
* [Clone](#clone) - Clones the Github repository 
* [Installation](#installation) - Installs the files into their proper directory 
* [Ports](#ports) - Changing the port from 80 to something more realistic
* [Testing](#testing) - Checks if the whole installation worked

**Advice**: to make sure everything works smoothly do ````sudo su```` to be super user

## Environment 
Setting up all the programs needed to run _The Orange Alliance_

### SSH
You can connect to the server with the `ssh` command:
````bash  
$ ssh -p [port] [hostname]@[hostIP]
````  
If successful you will be in the home directory for the user which is `~/.`  
**Tip**: you do not have to use SSH, if you open terminal though the graphical interface (if you have a monitor connected to the server) it is the same process.

#### Update

````bash
$ sudo apt-get update && sudo apt-get upgrade
````

#### Apache2

````bash
$ sudo apt-get install apache2
````

#### PHP

````bash
$ sudo apt-get install libapache2-mod-php5 php5
````

````bash
$ cd /var/www/html | ls -laG
````

#### PHPxMongoDB

http://blog.programster.org/debian-8-install-mongodb-php-driver/

````bash
$ sudo apt-get install php5-dev php5-cli php-pear -y
````

````bash
$ sudo pecl install mongo  
````
answer 'no'

````bash
$ sudo nano phpinibash.sh
````

````bash
#!/bin/bash
SEARCH='; If you wish to have an extension loaded automatically, use the following'
REPLACE='extension=mongo.so\n; If you wish to have an extension loaded automatically, use the following'
FILEPATH="/etc/php5/apache2/php.ini"
CLI_FILEPATH="/etc/php5/cli/php.ini"
sudo sed -i "s:$SEARCH:$REPLACE:" $FILEPATH
sudo sed -i "s:$SEARCH:$REPLACE:" $CLI_FILEPATH

# Restart Apache to take effect
sudo service apache2 restart
````
Control + X, Shift + Y, Enter


````bash
sudo chmod +x phpinibash.sh
````

````bash
$ php --ri mongo
````

## The Orange Alliance

### Clone
Do ````sudo su```` to be super user.
I recommend you use your root home directory to do this step as root: `$ cd ~`; otherwise good luck!  
Use git to download the master branch of the repository.
````bash
$ git clone "https://github.com/TheOrangeAllianceNet/TheOrangeAlliance.git"
````

### Installation
This is probably the hardest part of the installation.
This [article](https://julienrenaux.fr/2015/04/06/changing-apache2-document-root-in-ubuntu-14-x/) really helped configure Apache2 to the correct directory. If you follow each step it'll almost work.

**Tip**: when using the `nano` editor in terminal to select options use the 'Control' key. i.e. to exit press 'Control' and 'x' at the same time.  

After you've complete the article there are certain files you have to make sure have correct permissions.
Use our [terminal](Contributing-Terminal) wiki to make sure every folder between `/` and `html` in _The Orange Alliance_ directory have 755 permissions. This [article](http://www.elated.com/articles/understanding-permissions/) explains what the numbers means nicely.

#### Port
The default port is 80 and most ISP do not allow you to use port 80, meaning you have to change the external port.

You'll also have to port forward your new port with your router.  
Depending on your router there are many ways to port forward; google how to port forward (with your router). 
 
Basically you'll need to figure out the server internal ip (something like 192.168.1.##) and add a port forwarding in your router.  

Running this command will show you all the ip you have on your computer, eth is ethernet, lo is loop and is not helpful.
````bash
$ ifconfig
````
If you used SSH then you should already know your internal ip of your server.  
**Advice**: by this step your Apache2 server should be running, you can test this by going to a browser and typing in 192.168.1.## (the number depends on the internal ip of the computer hosting the server).

### Testing
Once you've port forwarded everything you can test your connection!  
Go to google and search 'whats my ip' and paste that into your browser as [your ip]:[your port].  

If you are stuck or there is an issue with this wiki then contact us at contact@theorangealliance.net.

_By [Michael Leonffu](/MichaelLeonffu) March 26, 2017_