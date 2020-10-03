# Windows
1. Install Node.js and NPM by going to nodejs.org to download the latest version.
2. Open Node.js Command Prompt application that was installed.
3. Run the command *npm install -g create-react-app*
4. Run the command *npx create-react-app <name of project> --use-npm*

This will create a folder for the project, and create files and folders for the project.

# Linux
```
npm init react-app <project folder name>
```
# Configuration
## Optional Dependencies
*popper.js* needs to be in there for Bootstrap 4
```
npm install --save typescript popper.js bootstrap @popperjs/core react-icons lodash jquery moment react-moment

```
## Modify package.json File
Before you build the project make sure to add a value for homepage to the package.json file in the root folder of the project. This will allow you to run the web app without running 'npm start'. 
```
"homepage": "./",

"homepage": "https://<username>.github.io",
```

# Build Project
This will run 'react-scripts build' and copy minimized files from the 'src' folder to the 'build' folder which can then be copied to a server.
```
npm run build
```
## Running a Built App
Install the *serve* utility to create server for the app in the build directory.
```
sudo npm install -g serve
serve -s <build directory location>
```
# Test Project
This will run 'react-scripts test' to test the scripts. 
```
npm test
```

# ESLint TypeScript Dependencies
```
npm i @typescript-eslint/eslint-plugin --save-dev
npm install @typescript-eslint/parser --save-dev

npm install tsutils --save-dev
```
# Creating State
```
constructor() {
    this.state = {
        jsonObject: [],
        lastIndex: 0
    }
}
```
# Working with JSON
### Sample JSON
```
[
    {
        numberProperty: 0,
        stringProperty: "String 1",
        arrayProperty: ["Array Value 1", "Array Value 2", "Array Value 3"],
        objectProperty: [{id: 1, text: "Object Value 1"}],
        booleanProperty: true,
        nullProperty: null
    }
]
```
## Fetching Data and Set State
```
fetch('./data.json') // File in the public folder or API Endpoint.
.then(data => data.json())
.then(json => {
    const items = json.map(item => {
         item.recordId = this.state.lastIndex; // Create a record ID based off of the lastIndex property in the state object.
         this.setState({ lastIndex: this.state.lastIndex + 1 }); // Increments and updates the lastIndex property in the state object.
         return item;
    });
    // 
    this.setState({
        jsonObject: items // Sets the jsonObject property in the state object to the newly mapped object.
    });
});
```
## Add JSON to State
```
addToState(item) {
    let tempJsonObject = this.state.jsonObject;
    item.recordId = this.state.lastIndex;
    tempJsonObject.unshift(item); // Add the new item to the temporary JSON object.
    this.setState({
        jsonObject: tempJsonObject, // Sets the JSON object value to the updated temporary JSON object.
        lastIndex: this.state.lastIndex + 1; // Increases the item/index count.
    });
}
```
## Update JSON in State
```
updateInState(propertyName, propertyValue, id) {
    let tempJsonObject = this.state.jsonObject;
    let itemIndex = findIndex(this.state.jsonObject, {recordId: id}); // lodash findIndex searches for a matching property then returns it's index.
    tempJsonObject[indexIndex][propertyName] = propertyValue; // Sets new value to the JSON property.
    this.setState({
        jsonObject: tempJsonObject, // Sets the JSON object value to the updated temporary JSON object.
    });
}
```
## Remove JSON from State
```
removeFromState(item) {
    let tempJsonObject = this.state.jsonObject;
    tempJsonObject = without(tempJsonObject, item); // lodash without removes a matching object then returns an update object.
    this.setState({
        jsonObject: tempJsonObject, // Sets the JSON object value to the updated temporary JSON object.
    });
}
```
# Binding Local Methods to this
### Bind in Constructor (Recommended)
```
constructor() {
    super();
    this.localMethod = this.localMethod.bind(this);
}

localMethod() {}

render() {
    return <componentName propOrEventHandler={this.localMethod()} />
}
```
### Bind in Render Method
```
localMethod() {}

render() {
    return <componentName propOrEventHandler={this.localMethod.bind(this)} />
}
```
### Class Property
```
localMethod = () => {}

render() {
    return <componentName propOrEventHandler={this.localMethod} />
}
```
# React Docker
Run a built app in detached mode on local port 81.
```
sudo docker run -d -it -p 81:5000 devfecta:0.1 serve -s app
```
Re-attach the app to the terminal to stop the app.
```
sudo docker attach <container name> 
OR
sudo docker stop <container name> // Stops the container 
```