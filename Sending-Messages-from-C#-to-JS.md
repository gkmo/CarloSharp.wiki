This tutorial is based on the Hello-World.

## Create a JS file called app.js in the wwwroot folder

```javascript
function onMessageFromCSharp(message) {
    document.getElementById('myLabel').innerHTML = message;
}

window.addEventListener('ipc-intialized', function (event) {
    console.log('Listening messages on channel: message-from-csharp');
    window.ipc.on('message-from-csharp', onMessageFromCSharp);
});
```

## Modify the index.html to load the new app.js file and add a div called myLabel

```html
<!DOCTYPE html>
<html>
    <head>
        <title>Carlo# - Hello World</title>
        <script src="app.js"></script>
    </head>
    <body>
        Hello World!

        Current date/time: <div id="myLabel"></div>
    </body>
</html>
```

