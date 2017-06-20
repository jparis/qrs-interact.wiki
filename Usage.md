To use the qrs-interact module, first you must create a new instance.

`var <variableName> = new qrsInteract(<someHostname>);`

Once you have initialized an instance, GET, POST, PUT, and DELETE all return promises. They can be used as follows. Note that the result has two properties, 'body' and 'statusCode'.

```
<instanceName>.Get(<somePath>)
    .then(function(result)
    {
        // do some work
    })
    .catch(function(error)
    {
        // catch the error
    });
```

**Example**

_Get_

```
var qrsInteract = require('qrs-interact');

var instance1 = new qrsInteract("localhost");

instance1.Get('about')
    .then(function(result)
    {
        console.log(result.statusCode);
        console.log(result.body);
    })
    .catch(function(error)
    {
        console.log(error);
    });
```

_Post_

```
var qrsInteract = require('qrs-interact');

var instance2 = new qrsInteract("localhost");

instance2.Post(
    'tag',
    {
        id: "2454e69a-d2fe-4d1a-bc64-52c5b4232e87",
        name: "testTag",
        privileges: null
    },
    'json'
).then(function (result) {
    console.log(result.body);
});
```


#### Debugging  
In order to debug qrs-interact, you will need to launch VS Code as an Administrator (you can do this by right clicking on the VS Code icon and choosing `Run as administrator`). Once VS Code is open, you can choose the `Debug` menu on the far left, and hit the `play` button beside the word `Debug` at the top left. The output will be displayed in the `Debug Console` at the bottom.


#### Advanced Configuration  
It is possible to override the default settings (port number, certificate location, etc), for both custom and remote installs. For more information please visit the [**Custom Configuration**](https://github.com/eapowertools/qrs-interact/wiki/Custom-Configuration) page.