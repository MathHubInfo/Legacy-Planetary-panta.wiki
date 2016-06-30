# Prerequisites
first make sure that all Prerequisites are installed  
for that you need to install the following:
```shell
sudo apt-get update
sudo apt-get install apache2 mysql-server php-mysql php libapache2-mod-php php-mcrypt
```


If a mysql-root password was not already set before, you will have to set it now.  
Next you will have to secure your sql server by executing `mysql_secure_installation`.  
This start an interactive command-line that will secure your sql server.  


Then you should edit `/etc/apache2/mods-enabled/dir.conf` and move the "index.php" to the front, directly after "DirectoryIndex". This way apache will prefer php over other files. Don't forget to restart apache via `sudo service apache2 restart`.  

#Drupal
First you need to install "drush". This is done by
```
sudo apt-get install drush
```
To download and install drupal, execute `sudo drush dl drupal-7` in the apaches web directory (e.g. `/var/www/html`)