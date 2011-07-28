Here are the most frequent problems you can get while using the demo (remember that it's just a demo!). If your problem is not here, you can create an [issue](https://github.com/easysoa/easysoa-model-demo/issues).

### Discovery by browsing: suspends on "connecting...", or the services don't appear

* Try refreshing the page
* Maybe the service registry isn't launched yet, depending on your machine it could take several minutes (you can check its status by opening the log file `log/serviceRegistry.log`)

### SCA import: My application doesn't appear

* Try logging out and in again, it's probably a caching problem

### Service registry: Some services have the "Call it!" button disabled

* As this is a demo, the EasySOA Light part is highly mocked and pre-generated. For now, only two services can be called through EasySOA Light.

### Service registry: The dashboard values aren't up to date

* Unfortunately, we met indeed some caching problems with the services dashboard. You can try restarting Nuxeo to refresh the cache.

### EasySOA Light: The Smart Travel service returns en "Error code 0"

* Something has not been properly launched, probably because a server wasn't ready yet before to start the next one. Try to re-launch manually the `frascati/start-lightTravelProxy.sh` script.