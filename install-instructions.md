# Prerequisites
first make sure that all Prerequisites are installed  
for that you need to install the following:
```shell
sudo apt-get update
sudo apt-get install apache2 mysql-server php5-mysql php5 libapache2-mod-php5 php5-mcrypt php5-gd
```


If a mysql-root password was not already set before, you will have to set it now.  
Next you will have to secure your sql server by executing `mysql_secure_installation`.  
This start an interactive command-line that will secure your sql server.  


Then you should edit `/etc/apache2/mods-enabled/dir.conf` and move the "index.php" to the front, directly after "DirectoryIndex". This way apache will prefer php over other files. Don't forget to restart apache via `sudo service apache2 restart`.  

#Drupal
First you need to install "drush" as this will help for keeping drupal up to date. This is done by
```
sudo apt-get install drush
```

### database
next you want to login to the database via
```shell
mysql -u root -p
```
to create a database for your drupal execute
```
CREATE DATABASE databasename CHARACTER SET utf8 COLLATE utf8_general_ci
```
to create the drupal sql user and add privileges do
```sql
CREATE USER 'dp_user'@'localhost' IDENTIFIED BY 'password';
GRANT SELECT, INSERT, UPDATE, DELETE, CREATE, DROP, INDEX, ALTER, CREATE TEMPORARY TABLES ON databasename.* TO 'username'@'localhost';
```

Now you need to clone the panta github into apache's web directory (`/var/www/html`).
```shell
sudo git clone https://github.com/KWARC/planetary_panta.git
```

To select the panta directory as apaches root dir, edit the file `{apchedir}/sites-available/000-default.conf`  
and change the "DocumentRoot" to the right directory (eg. `/var/www/html/planetary_panta`).  
Then restart apache via `sudo service apache2 restart`.  


Now you want to access your server via `http://localhost/` and follow the instructions.  
Make sure to choose the "Panta Rhei profile" in the installation.  
You will probably have to create the settings file and add write permission to the directory.  
```shell
cd {drupalpath}
sudo cp sites/default/default.settings.php sites/default/settings.php
sudo chmod -R -v agu+w sites/default/
```
After the installation make sure to remove write permission from the settings file via
```shell
sudo chmod -v agu-w sites/default/settings.php
```

### Helpful commands
use `--type=module` or `-type=theme` to see all enabled things
```shell
cd {drupal-dir}
sudo drush pm-list --type=module --status=enabled
```