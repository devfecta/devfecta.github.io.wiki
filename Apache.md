## Change Apache Port
The location of the ports file may vary, but this is the standard directory.
```
sudo nano /etc/apache2/ports.conf
```
Change Listen 80 to 8000
```
sudo service apache2 restart
```