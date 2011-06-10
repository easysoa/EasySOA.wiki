## Demo v1.0 (May 20, 2011) 

**On v1.0_20110520 branches**

### [[easysoa/easysoa-model-demo|https://github.com/easysoa/easysoa-model-demo]] (branch "master")

* The service registry and its implementation of a SOA model*
* A RESTful API to fill to the model
* The discovery by browsing feature

_*The service registry part only contains plugins to add to Nuxeo, refer to the readme for more information._

### [[easysoa/easysoa-demo-pureAirFlowers-proxy|https://github.com/easysoa/easysoa-demo-pureAirFlowers-proxy]]

* Web services of an imaginary company, implemented by a CXF server.
* REST/SOAP proxy implemented with Frascati (EasySOA Light proxy)
* WSDL2HTML xslt transformation to generate HTML form (EasySOA Light UI)

### [[easysoa/easysoa-demo-dist|https://github.com/easysoa/easysoa-demo-dist]]

Project for EasySOA contributors, used to tie all packages together.

## Current demo

**On master branches**

### [[easysoa/easysoa-model-demo|https://github.com/easysoa/easysoa-model-demo/tree/v2model]] (branch "v2model")

Same as the previous one, except that it implements a new version of the model, driven by some new use cases:

* SCA import
* REST API available for the Discovery by listening feature, based on Esper

### [[JGuillemotte/esper-frascati-poc|https://github.com/JGuillemotte/esper-frascati-poc]]

The goal of this proxy is to detect web-services and register them in Nuxeo (uses **v2model** branch of easysoa-model-demo).