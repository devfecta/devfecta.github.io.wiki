## Installation
```
sudo apt -y install apache2
```

## Apache2 Configuration
Copy the available sites configuration file and edit it.
```
sudo cp /etc/apache2/sites-available/000-default.conf /etc/apache2/sites-available/<site-name>.conf

sudo nano /etc/apache2/sites-available/<site-name>.conf
```
At a minimum add this to the new *<site-name>.conf* file in the VirtualHost block.
```
ServerAdmin webmaster@localhost
ServerName www.<domain-name>
ServerAlias <domain-name>
DocumentRoot /var/www/html/<site-directory/domain-name>

<Directory /var/www/<site-directory> >
        AllowOverride All
        DirectoryIndex index.php
</Directory>
```
Disable the old configuration and then enable the new configuration.
```
sudo a2dissite 000-default.conf

sudo a2ensite <site-name>.conf
```
Restart Apache2 after changes have been made.
```
sudo systemctl reload apache2
```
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
### Enable the configuration.
```
sudo a2enmod ssl
sudo a2enmod rewrite
sudo apache2ctl configtest
sudo systemctl restart apache2

sudo a2ensite default-ssl
sudo systemctl restart apache2
```

## Configure SSL on the Web Server
This example includes hosting multiple sites on one Apache server.
### Install CertBot (Cloudflare)
```
sudo snap install core; sudo snap refresh core
sudo apt remove certbot
sudo snap install --classic certbot
sudo ln -s /snap/bin/certbot /usr/bin/certbot
sudo snap set certbot trust-plugin-with-root=ok
sudo snap install certbot-dns-cloudflare
```
### Create a Credentials File (Cloudflare)
```
mkdir ~/.ssl/certbot
nano ~/.ssl/certbot/cloudflare.ini
dns_cloudflare_api_token = <token>  // Get API token from Cloudflare
```
### Install SSL Certificate (Cloudflare)
```
sudo certbot certonly --dns-cloudflare --dns-cloudflare-credentials ~/.ssl/certbot/cloudflare.ini --dns-cloudflare-propagation-seconds 60 -d <domain-name> -d www.<domain-name> -i apache
```

```
sudo cp /etc/apache2/sites-available/default-ssl.conf /etc/apache2/sites-available/<domanin-name>-ssl.conf
```
Edit these properties.
```
ServerAdmin <test@example.com>
ServerName www.<domain-name>
DocumentRoot /var/www/html/<domain-name>

SSLCertificateFile      <location-of-the-pem-file>  /etc/letsencrypt/live/example.com/chain.pem
SSLCertificateKeyFile   <location-of-the-pem/key-file>  /etc/letsencrypt/live/example.com/key.pem

BrowserMatch "MSIE [2-6]" \
                nokeepalive ssl-unclean-shutdown \
                downgrade-1.0 force-response-1.0
```

### Enable the configuration.
```
sudo a2enmod ssl
sudo a2enmod rewrite
sudo apache2ctl configtest
sudo systemctl restart apache2

sudo a2ensite <domain-name>-ssl
sudo systemctl restart apache2
```


## List All Enabled Virtual Hosts
```
apache2ctl -S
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