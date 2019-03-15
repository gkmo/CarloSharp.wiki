This tutorial is based on the Hello-World.

## Create a JavaScript file to listen messages from the C# code

Create a file called app.js in the wwwroot folder

```javascript
function onMessageFromCSharp(message) {
    document.getElementById('myLabel').innerHTML = message;
}

window.addEventListener('ipc-intialized', function (event) {
    console.log('Listening messages on channel: message-from-csharp');
    window.ipc.on('message-from-csharp', onMessageFromCSharp);
});
```

## Update the wwwroot/index.html file

Modify the index.html to load the new app.js file and add a div called myLabel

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

## Update the Program.cs

Modify the Program.cs to instantiate a Thread that will keep sending the current Date/Time to the UI every send 

```cs
using System;
using System.Threading;

namespace CarloSharp.Samples.HelloWorld
{
    class Program
    {
        private static ManualResetEvent _exitEvent = new ManualResetEvent(false);
        
        static void Main(string[] args)
        {
            var app = Carlo.Launch(new Options());

            app.ServeFolder("./wwwroot");

            app.Load("index.html");

            app.Exit += OnAppExit;

            var thread = new Thread((s) =>
            {
                while (true)
                {
                    app.MainWindow?.SendIpcMessageAsync("message-from-csharp", DateTime.Now.ToString());

                    Thread.Sleep(1000);
                }
            });

            thread.IsBackground = true;
            thread.Start();

            _exitEvent.WaitOne();
        }

        private static void OnAppExit(object sender, EventArgs args)
        {
            _exitEvent.Set();
        }
    }
}
```
