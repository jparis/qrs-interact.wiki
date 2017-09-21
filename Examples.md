The following here is some different examples of `index.js` files that perform various tasks.


#### Get and list all users  
```
var qrsInteract = require('qrs-interact');

var instance = new qrsInteract("localhost");

instance.Get('user')
    .then(function(result)
    {
        console.log(result.body);
    })
    .catch(function(error)
    {
        console.log(error);
    });
```


#### Get and list all tag names  
```
var qrsInteract = require('qrs-interact');

var instance = new qrsInteract("localhost");

instance.Get('tag')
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


#### Add a tag
```
var qrsInteract = require('qrs-interact');

var instance = new qrsInteract("localhost");

instance.Post(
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


#### Get and filter on users  
```
var qrsInteract = require('qrs-interact');

var instance = new qrsInteract("localhost");

instance.Get("user?filter=userDirectory eq 'myUserDirectory'")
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


#### Import an app
```
var qrsInteract = require('qrs-interact');
var fs = require('fs');

var fileName = "someLocationToAnApp";
var appStream = fs.createReadStream(fileName);

var instance = new qrsInteract("localhost");

instance.Post(
    'app/upload?name=' + "someAppName",
    appStream,
    'vnd.qlik.sense.app'
).then(function (result) {
    console.log(result.body);
});
```