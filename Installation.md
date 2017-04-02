This article outlines the installation of _The Orange Alliance_ environment on a raspberry pi running Raspbian.

It's **recommended** you know some basic terminal commands, you can use this [article](/TheOrangeAllianceNet/TheOrangeAlliance/wiki/Contributing-Terminal) to review a few.

**WARNING**: No data will show if you're installing _The Orange Alliance_ v1.0.0-beta release.

**Developers**: you do not need to do a full installation of _The Orange Alliance_ to develop (with the exception of AJAX and MongoDB). Refer to [Local Development Environment](/TheOrangeAllianceNet/TheOrangeAlliance/wiki/Local-Development-Environment) for a lighter and easier development environment setup.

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

This command will be reused several times, installs program with superuser permissions:  
````bash
$ sudo apt-get [program]
````

### SSH
You can connect to the server with the `ssh` command:
````bash  
$ ssh -p [port] [hostname]@[hostIP]
````  
**Tip**: you do not have to use SSH, if you open terminal though the graphical interface (if you have a monitor connected to the server) it is the same process.

### Update
This makes sure you are using the most current version of Raspbian.  

````bash
$ sudo apt-get update && sudo apt-get upgrade
````

### Apache2
Apache2 is the HTML sever we are using.

````bash
$ sudo apt-get install apache2
````

### PHP
PHP is the script which communicates to the backend database.  

To install PHP:  
````bash
$ sudo apt-get install libapache2-mod-php5 php5
````

Make sure that both PHP and Apache2 installed properly:  
````bash
$ cd /var/www/html | ls -laG
````
You should see some files, `index.php`; in the same directory.  
To see contents of the file:  
````bash
$ cat index.php
````

### PHPxMongoDB
In order for PHP to be able to communicate with MongoDB install the PHPxMongoDB driver for PHP.  
This [article](http://blog.programster.org/debian-8-install-mongodb-php-driver/) does a good brief explanation of the installation process.  

This command installs developer tools to install the MongoDB driver:  
````bash
$ sudo apt-get install php5-dev php5-cli php-pear -y
````

This is the command that uses the tools installed above to install MongoDB Driver.
````bash
$ sudo pecl install mongo  
````
It'll prompt something and answer 'no'.  

Next you want to use this command to enter into the nano editor and make a file called `phpinibash.sh`
````bash
$ sudo nano phpinibash.sh
````

Once you're in the editor copy and paste this:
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
Type in; Control + X, Shift + Y, then Enter to leave the nano editor once you are done.  

Set execute permissions to `phpinibash.sh` and run it.  
````bash
$ sudo chmod +x phpinibash.sh
$ ./phpinibash.sh
````

To make sure it all works this command should return something.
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

DocumentRoot is the same as running the command `pwd` in the html folder of where TheOrangeAlliance was installed with `/` at the end of it; For instance: `/root/TheOrangeAlliance/html/`.

**Tip**: when using the `nano` editor in terminal to select options use the 'Control' key. i.e. to exit press 'Control' and 'x' at the same time.  

After you've complete the article there are certain files you have to make sure have correct permissions.
Use our [terminal](Contributing-Terminal) wiki to make sure every folder between `/` and `html` in _The Orange Alliance_ directory have 755 permissions. This [article](http://www.elated.com/articles/understanding-permissions/) explains what the numbers means nicely.

### Port
The default port is 80 and most ISP do not allow you to use port 80, meaning you have to change the external port.

You'll also have to port forward your new port with your router.  
Depending on your router there are many ways to port forward; google how to port forward (with your router). 
 
Basically you'll need to figure out the server internal ip (something like 192.168.1.##) and add a port forwarding in your router.  

Running this command will show you all the ip you have on your computer, eth is ethernet, lo is loop and is not helpful.
````bash
$ ifconfig
````
If you used SSH then you should already know your internal ip of your server.  

You'll have to change the port that Apache2 is listening from.
````bash
cd /etc/apache2
nano ports.conf 
````
Change `Listen 80` to which ever port you'll be using internally.  

**Advice**: by this step your Apache2 server should be running, you can test this by going to a browser and typing in 192.168.1.## (the number depends on the internal ip of the computer hosting the server).

### Testing
Once you've port forwarded everything you can test your connection!  
Go to google and search 'whats my ip' and paste that into your browser as [your ip]:[your port].  

If you are stuck or there is an issue with this wiki then contact us at contact@theorangealliance.net.

_By [Michael Leonffu](/MichaelLeonffu) March 26, 2017; Last edited by [Michael Leonffu](/MichaelLeonffu) March 27, 2017_

sudo apt-get purge libreoffice wolfram-engine sonic-pi scratch
sudo apt-get autoremove
sudo apt-get update
sudo apt-get upgrade
https://docs.mongodb.com/manual/tutorial/install-mongodb-on-debian/
sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 0C49F3730359A14518585931BC711F9BA15703C6
echo "deb http://repo.mongodb.org/apt/debian jessie/mongodb-org/3.4 main" | sudo tee /etc/apt/sources.list.d/mongodb-org-3.4.list
sudo apt-get update
sudo apt-get install -y mongodb-org


