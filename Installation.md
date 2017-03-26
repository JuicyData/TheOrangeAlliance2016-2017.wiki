This article outlines the installation of The Orange Alliance environment on a raspberry pi running Raspbian.

### Environment:
* [Update](#update) - Updates and Upgrades Raspbian 
* [Apache2](#apache2) - HTML server
* [PHP](#php) - PHP and PHPxApache2 driver; allows Apache2 to communicate to Data Base (for AJAX)
* [PHPxMongoDB](#phpxmongodb) - PHPxMongoDB driver, php to communicate to MongoDB server (for AJAX)

### The Orange Alliance:
* [Download]
* [Installation]
* [Testing]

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

_By [Michael Leonffu](/MichaelLeonffu) March 26, 2017_