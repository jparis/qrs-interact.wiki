The following here is some different examples of `index.js` files that perform various tasks.


####Get and list all users  
```
var qrsInteract = require('qrs-interact');

var instance1 = new qrsInteract("localhost");

instance1.Get('user')
    .then(function(result)
    {
        console.log(result.body);
    })
    .catch(function(error)
    {
        console.log(error);
    });
```


####Get and list all tag names  
```
var qrsInteract = require('qrs-interact');

var instance1 = new qrsInteract("localhost");

instance1.Get('tag')
    .then(function(result)
    {
        result.body.forEach(function(element) {
            console.log(element.name)
        }, this);
    })
    .catch(function(error)
    {
        console.log(error);
    });
```