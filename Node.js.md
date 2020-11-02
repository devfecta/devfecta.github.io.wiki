# Install Node.js (Linux)
```
sudo apt install nodejs
```
## Install a Specific Version
Installs the PPA to get the specified version.
```
curl -sL https://deb.nodesource.com/setup_14.x -o nodesource_setup.sh
sudo bash nodesource_setup.sh
sudo apt install nodejs
```
# Update Node.js
Latest Stable Version
```
sudo npm cache clean -f

sudo npm install -g n

sudo n stable
```
Once updated close the terminal window to see the change.
### Update NodeJS Dependencies
```
npm outdated // Lists outdated packages

sudo npm install -g
```
Once updated close the terminal window to see the change.
### Install Express and Express Generator
Create a skeleton application that can be ran with *npm start*.
```
// Templating Options Pug or EJS
npm install express --view=pug --save
npm install express --view=ejs --save

npx express-generator

npm install
```
### Running a JavaScript File
```
node <filename>.js
```
## Install SSL Certificate
### Generating Certificate
```
sudo apt -y update
sudo apt install software-properties-common
sudo add-apt-repository universe
sudo apt -y update
sudo apt install certbot
```
#### Basic Certbot (Option 1)
```
sudo certbot certonly --standalone
```
#### Webroot for Auto Renewals (Option 2)
```
certbot certonly --webroot -w /var/www/example/ -d www.example.com -d example.com
```
#### Test Installation
```
sudo certbot renew --dry-run
```
#### View Certificate Information
```
sudo certbot certificates
```
#### Renew Certificate
NOTE: Before you renew the certificate you must stop the Node server, and then restart the server when it is renewed.
```
sudo certbot renew --standalone
```
# Express Server
## Initial Configuration
### Express Server Module
```
npm install --save express
```
### ES6
```
npm install --save-dev @babel/core @babel/node @babel/preset-env
```
When using Babel use this command to start the server:
```
npx babel-node <location of the server.js>
```
### Handling Post Data
```
npm install --save body-parser
```
### Nodemon
Watches for file changes then restarts the node server after a change is saved.
```
npm install --save-dev nodemon
```
Once Nodemon is installed use:
```
npx nodemon --exec <command used to start the server>
```
To make the server's run command shorter add this to the scripts property in server's package.json file.
```
"scripts": {
    "start": "npx nodemon --exec npx babel-node src/server.js"
  }
```
Now to start the sever just run *npm start*