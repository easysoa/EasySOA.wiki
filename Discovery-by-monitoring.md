Discovery by monitoring is done by an HTTP proxy server.

The goal of this proxy is to detect web-services and register them in Nuxeo. It works only with WSDL and REST web-services at this moment.
It is built to run with Frascati (1.4 or more).
This proxy accept HTTP "GET" and HTTP SOAP POST requests. The original messages are not modified.

To use it, you just have to tell your own services to use it as an HTTP proxy. You can either use the one that is builtin in the release (available at `http://localhost:8082/`), or deploy and run your own instance in your information system. In this last case, the SCA component name to launch is "httpProxy". This component describes the http proxy and the http proxy driver interface. 

See the HTTP Proxy readme for more informations : [[https://github.com/easysoa/esper-frascati-poc/blob/master/README.md]]