
Writing in progress


***
***
# Obsolte informations about Sca Import


## Sources location

The source code is available in the [easysoa-model-demo](https://github.com/easysoa/easysoa-model-demo) repository. All code regarding SCA import is located in the [[plugins/easysoa-model-demo-core|https://github.com/easysoa/easysoa-model-demo/tree/master/plugins/easysoa-model-demo-core]] Maven project, except for the XHTML file (in [[plugins/easysoa-model-demo-web|https://github.com/easysoa/easysoa-model-demo/tree/master/plugins/easysoa-model-demo-web]]).

See [[Development Environment]] to install all needed programs, and **easysoa-demo-dist**'s [README.md](https://github.com/easysoa/easysoa-demo-dist/blob/master/README.md) to set up your projects and build them.

## Current features

Parses any `.composite` file to import services to the model. For now, it recognizes:

* _&lt;binding.ws>_ tags (WS bindings)
* _&lt;binding.rest>_ tags (REST bindings)

**Limitations**: For now, the import is quite basic, since it assumes all services come from the same application.

## Architecture

The `.composite` parsing is done using something close to the [[visitor pattern|http://en.wikipedia.org/wiki/Visitor_pattern]]: the XML parsing is done once, and several visitor implementations are used to handle each piece of information as they come. There is one visitor per tag type.

The package containing all SCA-related sources is **org.easysoa.sca**. It can be found in the [[easysoa-model-demo-core|https://github.com/easysoa/easysoa-model-demo/tree/master/plugins/easysoa-model-demo-core/src/main/java/org/easysoa]] bundle.

* _SCAVisitor_ is the interface to be implemented by all visitors. It is currently implemented by four classes, that allow to browse Service and Service references data for both WS and REST services.

[[Visitors.png]]

* _SCAImportBean_ is used to handle web requests.
* _SCAImporter_ is used by the bean to effectively import the SCA contents, by parsing the XML and call all visitors each time a tag of interest is found.
