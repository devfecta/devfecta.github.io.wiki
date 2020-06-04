# Child Theme
Create a child theme to prevent the overwrite custom changes to the parent theme.

1. Create a directory for the child theme named <parent theme name>-Child
2. Create these files in the child theme's directory: [DevFecta WordPress Child Theme Files](/devfecta/devfecta-public-repository/src/master/WordPress/Child%20Theme/)
    - functions.php
    - style-login.css
    - style-login.js
    - style.css
    - screenshot.jpg for child theme thumbnail (1200 x 900 pixels)
    - favicon.png for Gravatar/Favicon (512 x 512 pixels)
3. Upload these files to the `/wp-content/uploads directory` for custom background and logo on the WordPress login page:
    - LoginLogo.png (512 x 512 pixels)
    - LoginBackground.png (2880 x 1923 pixels)

# Configuration
## Apache2 Configuration
Copy the available sites configuration file and edit it.
```
sudo cp /etc/apache2/sites-available/000-default.conf /etc/apache2/sites-available/<site-name>.conf

sudo nano /etc/apache2/sites-available/<site-name>.conf
```
At a minimum add this to the new *<site-name>.conf* file in the VirtualHost block.
```
ServerName localhost
ServerAdmin webmaster@localhost
DocumentRoot /var/www/<site-directory>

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
## Permissions
Change WordPress directory ownership to *www-data* to make any updates and/or installations:
```
sudo chown -R www-data:www-data <WordPress Directory>
```
Change the permissions on the directories and files to be able to run WordPress Core, theme, and plugin updates.
```
sudo find /var/www/wordpress/ -type d -exec chmod 750 {} \;

sudo find /var/www/wordpress/ -type f -exec chmod 640 {} \;
```
Change WordPress directory ownership back to the user account after updates/installations:
```
sudo chown -R www-data:www-data <WordPress Directory>
```
Change WordPress Uploads directory ownership to the user account to allow uploading images to Media:
```
sudo chown -R <username>:www-data <WordPress Directory>/wp-content/uploads
```
To make file changes directly on the server change the owner permissions to the user account.
```
sudo chown -R <username>:www-data <WordPress Directory>
```
NOTE: If on the production server make sure to change the ownership back to *www-data*

The WordPress directory should be set to: *drwxr-x--- www-data www-data <WordPress Directory>*.

## Pretty URLs Configuration
```
sudo nano /etc/apache2/apache2.conf  // To change "Directory /var/www/" AllowOverride to All

sudo a2enmod rewrite

sudo systemctl restart apache2
```