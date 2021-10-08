# Installation
```
sudo apt -y install apache2
```
# Apache Configuration
This example includes hosting multiple sites on one Apache server.

Copy the configuration file in the available sites directory, and edit it.
```
sudo cp /etc/apache2/sites-available/000-default.conf /etc/apache2/sites-available/<domain-name>.conf

sudo nano /etc/apache2/sites-available/<domain-name>.conf
```
At a minimum add/modify this in the new .conf file in the VirtualHost block.
```
<VirtualHost *:80>
    ServerAdmin webmaster@localhost
    ServerName www.<domain-name>
    ServerAlias <domain-name>
    Redirect "/" "https://<domain-name>"    // Used to redirect traffic to HTTPS, if SSL is enabled.
    DocumentRoot /var/www/html/<domain-name>

    <Directory /var/www/<domain-name> >
        Options Indexes FollowSymLinks MultiViews
        AllowOverride All
        Require all granted
        DirectoryIndex index.<extension>  // The specific file used as the landing page.
    </Directory>
</VirtualHost>
```
### Disable Old Configuration
```
sudo a2dissite 000-default.conf
```
### Enable New Configuration
```
sudo a2ensite <domain-name>.conf
```
### Reload Apache2 Configuration File
```
sudo systemctl reload apache2
```
NOTE: When using systemctl, restart will terminate the service in question and restart it; reload will only reload the configuration file.

## Install SSL Certificate
This installation assumes Cloudflare in the domain name’s registrar.
### Install Cerbot
```
sudo snap install core; sudo snap refresh core

sudo apt remove certbot

sudo snap install --classic certbot

sudo ln -s /snap/bin/certbot /usr/bin/certbot

sudo snap set certbot trust-plugin-with-root=ok
```
### Install the Cloudflare Plugin for Certbot
```
sudo snap install certbot-dns-cloudflare
```
### Create a Credentials File
Get the API token from Cloudflare, and store it in an INI file that is stored in a protected location.
```
mkdir ~/.ssl/certbot

nano ~/.ssl/certbot/cloudflare.ini
```
Add the credential information to the INI file.
```
dns_cloudflare_api_token = <token>
```
### Change the Permissions on the Credentials File
```
sudo chmod 600 ~/.ssl/certbot/cloudflare.ini
```
### Install SSL Certificate
```
sudo certbot certonly --dns-cloudflare --dns-cloudflare-credentials ~/.ssl/certbot/cloudflare.ini --dns-cloudflare-propagation-seconds 60 -d <domain-name> -d www.<domain-name> -i apache
```
### Renew SSL Certificate
```
sudo certbot renew
```
If you need to stop and start a web server before you renew a certificate.
```
certbot renew --pre-hook "<server stop command>" --post-hook "<server start command>"
```
## SSL Configuration
NOTE: Install an SSL certificate before configuring Apache.

Copy the SSL configuration file in the available sites directory, and edit it.
```
sudo cp /etc/apache2/sites-available/default-ssl.conf /etc/apache2/sites-available/<domain-name>-ssl.conf

sudo nano /etc/apache2/sites-available/<domain-name>-ssl.conf
```
At a minimum add/modify this in the new .conf file in the VirtualHost block.
```
<VirtualHost _default_:443>
    ServerAdmin webmaster@localhost
    ServerName www.<domain-name>
    DocumentRoot /var/www/html/<domain-name>

    SSLCertificateFile      <location-of-the-pem-file>
    SSLCertificateKeyFile   <location-of-the-pem/key-file>

    <Directory /var/www/<domain-name> >
        Options Indexes FollowSymLinks MultiViews
        AllowOverride All
        Require all granted
        DirectoryIndex index.<extension>
    </Directory>

    BrowserMatch "MSIE [2-6]" \
                        nokeepalive ssl-unclean-shutdown \
                        downgrade-1.0 force-response-1.0
</VirtualHost>
```
NOTE: The SSLCertificateFile and SSLCertificateKeyFile values can be found by running this command.
```
sudo certbot certificates
```
### Enable SSL Modules
```
sudo a2enmod ssl

sudo a2enmod rewrite

sudo apache2ctl configtest
```
### Enable New Configuration
```
sudo a2ensite <domain-name>-ssl.conf
```
### Reload Apache2 Configuration File
```
sudo systemctl reload apache2
```
### List All Enabled Virtual Hosts
```
sudo apache2ctl -S
```
### Change Apache Ports
The location of the ports file may vary, but this is the standard directory.
```
sudo nano /etc/apache2/ports.conf
```
Change Listen 80 to 8000
### Reload Apache2 Server
```
sudo systemctl restart apache2
```
# Apache Working Directory
## Create a Working Directory
```
mkdir /var/www/html/<domain-name>
```
## Create a .htaccess File in the Working Directory
```
sudo nano /var/www/html/<domain-name>/.htaccess
```
### Add Configuration to the .htaccess File
```
Options -MultiViews
    RewriteEngine On
    RewriteCond %{REQUEST_FILENAME} !-f
    RewriteCond %{REQUEST_FILENAME} !-d
    RewriteRule ^ index.html [QSA,L]
```
## Create a robots File in the Working Directory
Prevents search engine crawling of specific directories.
```
sudo nano /var/www/html/<domain-name>/robots.txt
```
### Add Configuration to the robots.txt File
```
User-agent: *
Disallow: /<directory-name>/
Disallow: /<file-name>/
```

## Setting Up a New Website SSL Certificate REVISIT WIP
- Point IP to the new server
- Config /etc/apache2/sites-available/example.com.conf
- Disable site, if not already - sudo a2dissite example.com
- sudo certbot --apache -d example.com -d www.example.com
- Enable site - sudo a2ensite example.com
- Restart Apache - sudo systemctl restart apache2