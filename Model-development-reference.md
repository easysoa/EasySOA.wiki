## Model configuration

The EasySOA model extends the base Nuxeo model, whose configuration is in the contribution [CoreExtensions.xml] (http://explorer.nuxeo.org/nuxeo/site/distribution/current/viewComponent/org.nuxeo.ecm.core.CoreExtensions).

The current EasySOA model (still alpha) is configured & available in [easysoa-model-demo-core] (https://github.com/easysoa/easysoa-model-demo) at :

* property types : all schemas in [schemas] (https://github.com/easysoa/easysoa-model-demo/tree/master/plugins/easysoa-model-demo-core/src/main/resources/schemas)
* document types : in [OSGI-INF/core-type-contrib.xml] (https://github.com/easysoa/easysoa-model-demo/blob/master/plugins/easysoa-model-demo-core/src/main/resources/OSGI-INF/core-type-contrib.xml)
* document layout : in [OSGI-INF/ecm-type-contrib.xml] (https://github.com/easysoa/easysoa-model-demo/blob/master/plugins/easysoa-model-demo-core/src/main/resources/OSGI-INF/ecm-type-contrib.xml)


## Extending the model
The model can be further extended by providing Nuxeo bundles defining new data schemas and model contributions, as shown in the [Nuxeo Book Model Tutorial](http://community.nuxeo.com/static/dev-tutorial/firstbundle.html).
