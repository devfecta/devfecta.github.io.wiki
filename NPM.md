### Update NPM
```
sudo npm install -g npm OR sudo npm install npm@latest -g
```
### Install node_modules Folder
```
npm install
```
### Install a Package
For development and the package will get pushed to production.
```
npm install <package-name> --save
```
Just for the development environment.
```
npm install <package-name> --save-dev
```
### Install Package Globally
Doesn't install a package in the project folder.
```
npm install -g <package-name>
```
### Update NodeJS
Latest Stable Version
```
sudo npm cache clean -f

sudo npm install -g n

sudo n stable
```
Once updated close the terminal window to see the change.
### Install Express and Express Generator
Create a skeleton application that can be ran with *npm start*.
```
npm install express --view=pug --save

npx express-generator

npm install
```