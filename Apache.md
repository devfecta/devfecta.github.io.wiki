## Configure SSL on Local Machine
Generate a self signed certificate. *NOTE: The common name should be localhost*
```
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /etc/ssl/private/apache-selfsigned.key -out /etc/ssl/certs/apache-selfsigned.crt

sudo nano /etc/apache2/sites-available/default-ssl.conf
```
At a minimum add this to the new .conf file in the VirtualHost block.
```
ServerName localhost
ServerAdmin webmaster@localhost
DocumentRoot /var/www/<site-directory>
<Directory /var/www/sunsetyarn>
        AllowOverride All
        DirectoryIndex index.php
</Directory>

SSLCertificateFile /etc/ssl/certs/apache-selfsigned.crt
SSLCertificateKeyFile /etc/ssl/private/apache-selfsigned.key
```
Enable the configuration.
```
sudo a2enmod ssl
sudo a2enmod rewrite
sudo apache2ctl configtest
sudo systemctl restart apache2

sudo a2ensite default-ssl
sudo systemctl reload apache2
```
## Change Apache Port
The location of the ports file may vary, but this is the standard directory.
```
sudo nano /etc/apache2/ports.conf
```
Change Listen 80 to 8000
```
sudo service apache2 restart
```