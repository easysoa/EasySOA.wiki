**UPDATE everything is now in the [EasySOA](http://www.github.com/easysoa/EasySOA) repository (save for [issues](https://github.com/easysoa-model-demo/issues)), what follows is OBSOLETE**


Depending on what you need, you will have to clone one or more of these repositories. It is highly recommended to clone them in the same folder, since the Buildr [[packaging|Distributing EasySOA]] script needs so.

Exemple of command to clone a repository:

     git clone git@github.com:easysoa/easysoa-model-demo.git

Note that the address to use is the "git://..." one if you don't have writing rights. In order to get a specific version of the repository, you'll have to continue with:

     cd easysoa-model-demo
     git checkout 0.1

## Demo v0.1: on "0.1" tags

### [[easysoa/easysoa-model-demo|https://github.com/easysoa/easysoa-model-demo]]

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

## Current demo: on master branches

Includes all previous repositories, plus a few more. On the _master_ branch is implemented a new version of the model ([[easysoa/easysoa-model-demo|https://github.com/easysoa/easysoa-model-demo/tree/v2model]]), driven by some new use cases:
* SCA import
* REST API available for the Discovery by listening feature, based on Esper

### [[easysoa/esper-frascati-poc|https://github.com/easysoa/esper-frascati-poc]]

The goal of this proxy is to detect web-services and register them in Nuxeo.

### [[easysoa/EasySOADemoTravel|https://github.com/easysoa/EasySOADemoTravel]]

A demo SOA that makes use of various webservices.