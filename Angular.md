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
npm install @angular/cli  <-- Install Package Locally
sudo npm install -g @angular/cli  <-- Install Package Globally
```
## Create a New Angular App
```
ng new <my-app>  <-- Hit enter for the default settings.

cd <my-app>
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
ng serve -o  <-- Must be in the app folder to run this command.

ng serve --poll=2000 -o <-- Use poll if the hot-reload isn't working.
```
## Adds Support for an External Library
```
ng add @angular/material  <-- dependency name material.angular.io
```
# Components (View Model)
## Create a Component
```
ng generate component <component-name>
```
## Generated Files
* \<component-name\>.component.css
* \<component-name\>.component.html
* \<component-name\>.component.spec.ts
* \<component-name\>.component.ts
### Files Used to Implement a Component
* app.component.html <-- <component-name></component-name> or which ever component file you're using it in.
* app.module.ts  <-- import { ComponentName } from './component-name/component-name.component'; or which ever module file you're using it in.

# Services (Model)
A service is an instance of a class that can be made available to any part of your application using Angular's dependency injection system. Services are the place where you share data between parts of your application.
## Create a Service
```
ng generate service <service-name>
```
## Generated Files
* \<service-name\>.service.spec.ts
* \<service-name\>.service.ts
### Files Used to Implement a Component
* component-name.component.ts <-- import { ServiceName } from '../service-name.service';

# Angular Directives (View Model)
*ngFor  
*ngIf

# Http Requests
## Modules to Import for Making Server Requests
### app.module.ts
```
import { HttpClientModule } from '@angular/common/http';

@NgModule({
    imports: [
        HttpClientModule
    ]
})
```
### \<component-name\>.component.ts
```
import { Component, OnInit } from '@angular/core';
import { HttpClient } from '@angular/common/http';

export class ComponentName implements OnInit {
    myObject: object;

    constructor(private http: HttpClient) { }

    ngOnInit(): void {
        this.http.get<Object>(urlToData).subscribe(
            data => {
                this.myObject = data;
            }
        )
    }
}
```
# Pipes
Pipes are a way to write display-value transformations that you can declare in your HTML. A pipe takes in data as input and transforms it to a desired output. 
## Create a Custom Pipe
```
ng generate pipe <pipe-name>
```
## Generated Files
* \<pipe-name\>.pipe.spec.ts
* \<pipe-name\>.pipe.ts
### Files Used to Implement a Component
* \<component-name\>.component.ts <-- import { ServiceName } from '../service-name.service';
### Files Used to Implement a Component
* app.module.ts  <-- Is updated with an import and a new declaration.

# Binding
### Style Binding
```
<h1 [style.box-shadow]>
```
### Attribute Binding
```
<h1 [title]> or <h1 [attr.title]>
```
### Property Binding
```
<h1 [innerHtml]>
```
### Class Binding
```
<h1 [class.active]="1">

<h1 [class.active]="item == selectedItem"> <-- with comparison
```
# Production Build
For GitHub Pages
```
ng build --prod --output-path docs --base-href "https://kkelm.github.io/<repository-name>/"
```