The default configuration file with values is as follows:

```
{
	hostname: '',
	portNumber: 4242,
	localCertPath: 'C:/ProgramData/Qlik/Sense/Repository/Exported Certificates/.Local Certificates',
	repoAccount: 'UserDirectory=Internal;UserId=sa_repository',
	repoAccountUserDirectory: 'INTERNAL',
	repoAccountUserId: 'sa_repository',
	certificates: {
		client: path.resolve(localCertPath, 'client.pem'),
		client_key: path.resolve(localCertPath, 'client_key.pem'),
		server: path.resolve(localCertPath, 'server.pem'),
		server_key: path.resolve(localCertPath, 'server_key.pem'),
		root: path.resolve(localCertPath, 'root.pem')
	}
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