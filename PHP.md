## Install PHP (Ubuntu)
```
sudo apt install php libapache2-mod-php php-curl php-gd php-mbstring php-xml php-xmlrpc php-mysql
sudo systemctl restart apache2
```
## PDO
### Install MySQL PDO Extension
```
sudo apt install php<version-number>-gd php<version-number>-mysql
sudo phpenmod pdo_mysql
sudo service apache2 restart

```
## Error Reporting
### Display and Hide Errors
```
locate php.ini

/etc/php/<version number>/apache2/php.ini

sudo nano /etc/php/<version number>/apache2/php.ini
```
Set error_reporting to: 
*error_reporting = E_ALL ^ E_NOTICE ^ E_WARNING*

Set display_errors to: 
*display_errors = On*

Restart Apache for changes to take effect.
```
sudo service apache2 restart