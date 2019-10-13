# Installation
## Enable the NodeSource Repository and Install Node.js
Install curl if not installed.
```
sudo apt install curl
```
Close Terminal and open a new Terminal window.

**For a specific version of Node.js change the setup_10.x to the version. Example: setup_12.x**
```
curl -sL https://deb.nodesource.com/setup_10.x | sudo -E bash -
```
Install Node.js  
_The nodejs package contains both the node and npm binaries._
```
sudo apt install nodejs

node --version
npm --version
```
## Install Angular
```
npm install @angular/cli  <-- Locally
npm install -g @angular/cli  <-- Globally
```
## Create a New Angular App
```
ng new my-app  <-- Hit enter for the default settings.

cd my-app
```
## Create and Recreate the node_modules Directory
```
npm install  <-- Installs all of the module dependencies listed in the package.json file.
```
## Installing Specific Dependencies
```
npm install @angular/cli  <-- Installs a specific module dependency listed in the package.json file.
```
### Starting the Ng Server
```
ng serve --open  <-- Must be in the app folder to run this command.
```
## Adds Support for an External Library
```
ng add @angular/material  <-- dependency name material.angular.io
```
# Angular Directives
*ngFor  
*ngIf