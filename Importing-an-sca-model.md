##Importing an SCA model

From any page in Nuxeo, you can access the SCA import through a link in the top menu. It leads to a specific form when you can specify a *.composite* file to import.

[[scaimport1.png|height=300px]]

From there, you'll have to specify:

* The `.composite` file to import (for exemple, you can try to import the [[service proxy .composite|https://github.com/easysoa/easysoa-demo-pureAirFlowers-proxy/blob/master/pureAirFlowers-ServiceUiScaffolderProxy/src/main/resources/RestSoapProxy.composite]] used in the demo)
* The application where the data will be imported.

When the file will be submitted, the .composite XML will be parsed to extract relevant services, and add them to the Nuxeo repository:

[[scaimport2.png|height=300px]]

**Limitations**: For now, the import is quite basic, since it assumes all services come from the same application. It will also only import services exposed through REST or WS bindings.

During the import operation, the service hierarchy should be rebuilt, for exemple by grouping all WS that refer to the same WSDL under a single API.

##Developer information

For more technical information about how this works, see [[SCA Import]].