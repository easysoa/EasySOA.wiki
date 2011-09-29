In order to use this tool, you have to launch a specific HTTP proxy and configure your browser to use it.

* In order to launch the proxy and the EasySOA web server, run the `start-web.sh` (or `.bat`) script in the `easysoa-web` folder. The proxy will be launched on `http://localhost:8081`, so you will have to edit your browser's options to set the proxy to this address. Please make sure to remove any proxy exceptions (like localhost/127.0.0.1).
* In order to use the discovery by browsing client, browse to http://127.0.0.1:8083/easysoa/core/.