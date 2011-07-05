## Model configuration :

The EasySOA model extends the base Nuxeo model, whose configuration is in the contribution [CoreExtensions.xml] (http://explorer.nuxeo.org/nuxeo/site/distribution/current/viewComponent/org.nuxeo.ecm.core.CoreExtensions).

The current EasySOA model (still alpha) is configured & available in [easysoa-model-demo-core] (https://github.com/easysoa/easysoa-model-demo) at :

* property types : all schemas in [schemas] (https://github.com/easysoa/easysoa-model-demo/tree/master/plugins/easysoa-model-demo-core/src/main/resources/schemas)
* document types : in [OSGI-INF/core-type-contrib.xml] (https://github.com/easysoa/easysoa-model-demo/blob/master/plugins/easysoa-model-demo-core/src/main/resources/OSGI-INF/core-type-contrib.xml)
* document layout : in [OSGI-INF/ecm-type-contrib.xml] (https://github.com/easysoa/easysoa-model-demo/blob/master/plugins/easysoa-model-demo-core/src/main/resources/OSGI-INF/ecm-type-contrib.xml)

## Nuxeo base quick reference
* document types : see in [OSGI-INF/CoreExtensions.xml] (http://explorer.nuxeo.org/nuxeo/site/distribution/current/viewComponent/org.nuxeo.ecm.core.CoreExtensions) in nuxeo-core-xxx.jar in $NUXEO_HOME/nxserver/bundles
* [query reference & examples] (https://doc.nuxeo.com/display/NXDOC/NXQL)
* bundles, components & contributions : see [Nuxeo Explorer] (http://explorer.nuxeo.org/nuxeo/site/distribution/current)
* [javadoc] (http://community.nuxeo.com/api/nuxeo/5.4/javadoc)
