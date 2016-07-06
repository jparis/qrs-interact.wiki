To use the qrs-interact module, first you must create a new instance.

`var <variableName> = new qrsInteract(<someHostname>);`

Once you have initialized an instance, GET, POST, PUT, and DELETE all return promises. They can be used as follows.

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

```
var qrsInteract = require('qrs-interact');

var instance1 = new qrsInteract("abc.qlik.com");

instance1.Get('about')
    .then(function(result)
    {
        console.log(result);
    })
    .catch(function(error)
    {
        console.log(error);
    });
```


**Advanced Configuration**

It is possible to override the default settings (port number, certificate location, etc), for both custom and remote installs. For more information please visit the [**Custom Configuration**](https://github.com/eapowertools/qrs-interact/wiki/Custom-Configuration) page.