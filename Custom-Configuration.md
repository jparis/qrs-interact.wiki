The default configuration file with values is as follows:

```
{
    hostname: '',
    portNumber: 4242,
    localCertPath: 'C:/ProgramData/Qlik/Sense/Repository/Exported Certificates/.Local Certificates',
    repoAccount: 'UserDirectory=Internal;UserId=sa_repository',
    repoAccountUserDirectory: 'INTERNAL',
    repoAccountUserId: 'sa_repository',
}
```

Any of these properties can be overridden if trying to connect to a Qlik Sense Repository service that either has either a non-default setup, or if the service is running on a different machine.

###Example
If you would like to change the default port number, you can use qrs-interact as follows:

```
var qrsInteract = require('qrs-interact');

var config = {
    hostname: "machine.domain.come",
    portNumber: 4244
}

var qrsInteractInstance = new qrsInteract(config);
```

###Custom Headers
If you want custom headers, you can send a headers section in your configuration. If this is done, ALL headers will be overwritten with the exception of `X-Qlik-Xrfkey` as the cross side scripting xrfkey is handled by qrs-interact.

```
var config = {
    hostname: 'someHost.domain.com',
    headers: {
        'Header1': value1,
        'Header2': value2
    }
}
```