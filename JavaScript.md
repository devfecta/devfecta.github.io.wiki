# Arrays
## Looping Arrays
### .forEach()
```
anArray.forEach(function(item, index, array) {}, <The value for 'this'>)

// Brings into the function the value of each item in the array.
anArray.forEach(<functionName>(<arrayItemValue>) {
    <arrayItemValue>
})
//  Brings into the function the value and index of each item in the array.
anArray.forEach(<functionName>(<arrayItemValue>, <arrayIndex>) {
    <arrayItemValue> + ' ' +  <arrayIndex> 
})
// Changes the values in the array.
anArray.forEach(<functionName>(<arrayItemValue>, <arrayIndex>, <arrayIterated>) {
    <arrayIterated>[<arrayIndex>] = <arrayItemValue> + <aValue>
})
```
### .map()
```
anArray.map(function(item, index, array) {}, <The value for 'this'>)

// Brings into the function the value of each item in the array, and returns a new array.
anArray.map(<functionName>(<arrayItemValue>) {
    return <arrayItemValue>
})
//  Brings into the function the value and index of each item in the array, and returns a new array.
anArray.map(<functionName>(<arrayItemValue>, <arrayIndex>) {
    return <arrayItemValue> + ' ' + <arrayIndex> 
})
// Changes the values in the array, and returns a new array.
anArray.map(<functionName>(<arrayItemValue>, <arrayIndex>, <arrayIterated>) {
    return <arrayIterated>[<arrayIndex>] = <arrayItemValue> + <aValue>
})
```
### .filter()
The filter() method returns an array filled with all array elements that pass a test provided in a function.
```
anArray.map(function(item, index, array) {}, <The value for 'this'>)

```
### .reduce


# Cookies
### Create Cookies from Form Data
```
// Loop through all of the input elements, and create a name/value pair using the input's ID for the name.
formData.querySelectorAll('input').forEach( input => {
    document.cookie = input.id + '=' + input.value;
});
```
### Convert Cookies to JSON
```
let cookieObj = {};
// If there is more than one cookie. Split the cookies string by the ';' character and create an array of strings containing name/value pairs.
document.cookie.split(';').map( cookie = (cookie) => { 
    // Find the position of the the first '=' character in each array value.
    let firstEqualsCharacter = cookie.indexOf('=');
    // Create a 'name' variable with the value of the first half of the cookie string.
    let name = cookie.substring(0, firstEqualsCharacter).trim();
    // Create a 'value' variable with the value of the second half of the cookie string.
    let value = cookie.substring(firstEqualsCharacter+1, cookie.length).trim();
    // Add the name and value variables to the cookie object.
    cookieObj = {...cookieObj, [`${name}`]: value};
});
console.log(cookieObj);
```