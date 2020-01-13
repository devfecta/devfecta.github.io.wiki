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