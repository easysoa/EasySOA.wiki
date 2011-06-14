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

* _SCAVisitor_ is the interface to be implemented by all visitors.
* _SCAImportBean_ is currently used to handle web requests, parse the XML and call all visitors each time a tag of interest is found. It also implements two inline visitors, for WS and REST bindings.

This architecture has yet to be improved to ease the contribution of new visitors, mostly by separating more clearly the visitor implementations from the bean.