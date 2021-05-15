Welcome to the unity-prototype wiki!

This wiki will document how to interact with Unity through React and interacting with React through Unity.

## WebGL: Interacting with browser scripting
A Unity instance can be attatched to a canvas through the following code:
```
var myGameInstance = null;
  script.onload = () => {
    createUnityInstance(canvas, config, (progress) => {...}).then((unityInstance) => {
      myGameInstance = unityInstance;
      ...
```
### Calling Unity scripts functions from JavaScript
Unity functions may be called through javascript through the following code:
```
unityInstance.SendMessage(objectName, methodName, value);
```
Where **objectName** is the name of an object in your scene; **methodName** is the name of a method in the script, currently attached to that object; **value** can be a string, a number, or can be empty. For example:

```
unityInstance.send('MyGameObject', 'MyFunction');
unityInstance.send('MyGameObject', 'MyFunction', 5);

unityInstance.send('MyGameObject', 'MyFunction', 'MyString');
```
