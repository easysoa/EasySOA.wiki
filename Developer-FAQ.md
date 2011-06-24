## Model configuration :

The EasySOA model extends the base Nuxeo model, whose configuration is in the contribution [CoreExtensions.xml] (http://explorer.nuxeo.org/nuxeo/site/distribution/current/viewComponent/org.nuxeo.ecm.core.CoreExtensions).

The current EasySOA model (still alpha) is configured & available in [easysoa-model-demo-core] (https://github.com/easysoa/easysoa-model-demo) at :

* property types : all schemas in [schemas] (https://github.com/easysoa/easysoa-model-demo/tree/master/plugins/easysoa-model-demo-core/src/main/resources/schemas)
* document types : in [OSGI-INF/core-type-contrib.xml] (https://github.com/easysoa/easysoa-model-demo/blob/master/plugins/easysoa-model-demo-core/src/main/resources/OSGI-INF/core-type-contrib.xml)
* document layout : in [OSGI-INF/ecm-type-contrib.xml] (https://github.com/easysoa/easysoa-model-demo/blob/master/plugins/easysoa-model-demo-core/src/main/resources/OSGI-INF/ecm-type-contrib.xml)


## Manipulating the model remotely :

The easiest way is basically to send HTTP requests to Nuxeo, as in [NotificationTestCase] (https://github.com/easysoa/easysoa-model-demo/blob/master/plugins/easysoa-model-demo-rest/src/test/java/org/easysoa/test/rest/tools/NotificationTestCase.java)

* either by using the EasySOA REST API (alpha) to create Service, API or AppliImpl objects. We provide [a helper : RestNotificationFactory] (https://github.com/easysoa/easysoa-model-demo/blob/master/plugins/easysoa-model-demo-rest/src/test/java/org/easysoa/test/rest/tools/notification/RestNotificationFactory.java)
* or outside this perimeter (ex. queries), the Nuxeo Content Automation API. Nuxeo provides a comprehensive Java client, we provide [a helper : AutomationHelper] (https://github.com/easysoa/easysoa-model-demo/blob/master/plugins/easysoa-model-demo-rest/src/test/java/org/easysoa/test/rest/tools/automation/AutomationHelper.java)


## Testing in EasySOA Core / Nuxeo
To test (with JUnit) Nuxeo developments, there must be a runnning Nuxeo server, or at least part of it. There are several ways :

### Embedded Nuxeo using custom Feature annotations
Use a custom JUnit Feature, and annotations to configure an embedded Nuxeo deployment. Available features :

* EasySOAFeature : adds EasySOA bundle & document types to CoreFeature. Example : [SCAImportTest] (https://github.com/easysoa/easysoa-model-demo/blob/master/plugins/easysoa-model-demo-core/src/test/java/org/easysoa/sca/SCAImportTest.java)
* EasySOAServerFeature : adds a Jetty HTTP server. Example (still in the works, also adds custom vocabulary) : [VocabulariesTest] (https://github.com/easysoa/easysoa-model-demo/blob/master/plugins/easysoa-model-demo-core/src/test/java/org/easysoa/tests/VocabulariesTest.java)
* original Nuxeo Features : RuntimeFeature (bare runtime), CoreFeature (adds base document API). More at http://doc.nuxeo.com/display/CORG/Unit+Testing

### (older, obsolete) Embedded Nuxeo using Nuxeo helpers
Extend org.nuxeo.runtime.test.NXRuntimeTestCase, and use the deployBundle, deployContrib methods & others to configure an embedded Nuxeo deployment. Example : see org.nuxeo.ecm.core.storage.sql.SQLRepositoryTestCase

### Full Nuxeo deployment
Write tests that interact remotely with a manually deployed Nuxeo by extending [NotificationTestCase] (https://github.com/easysoa/easysoa-model-demo/blob/master/plugins/easysoa-model-demo-rest/src/test/java/org/easysoa/test/rest/tools/NotificationTestCase.java), or using other remote interaction alternatives as described above.


## Nuxeo base quick reference
* document types : see in [OSGI-INF/CoreExtensions.xml] (http://explorer.nuxeo.org/nuxeo/site/distribution/current/viewComponent/org.nuxeo.ecm.core.CoreExtensions) in nuxeo-core-xxx.jar in $NUXEO_HOME/nxserver/bundles
* [query reference & examples] (https://doc.nuxeo.com/display/NXDOC/NXQL)
* bundles, components & contributions : see [Nuxeo Explorer] (http://explorer.nuxeo.org/nuxeo/site/distribution/current)
* [javadoc] (http://community.nuxeo.com/api/nuxeo/5.4/javadoc)


## FAQ

#### How can I reset all Nuxeo data?
Simply remove the `nxserver/data` folder from Nuxeo (in the EasySOA package, Nuxeo is filed under the `serviceregistry` folder).

#### Get all sources
mvn dependency:sources

#### FraSCAti doesn't work
* build problem : full build requires frascati dependencies download -> can't change that
* release problem : custom launchers don't work -> replaced by custom distribution by INRIA, TODO end of May patched release

#### Maven doesn't work (FraSCAti, Nuxeo)
 * OutOfMemory errors : increase maven's RAM by adding -Xmx512m either in your mvn.sh/.bat or if in Eclipse (especially with an external installation of maven) in Run configuration > JRE parameters

#### I get pom errors when trying to build Nuxeo

    maven-resources-plugin prior to 2.4 is not supported by m2e. Use maven-resources-plugin version 2.4 or later.
    Plugin execution not covered by lifecycle configuration: org.jvnet.maven.incrementalbuild:incremental-build-plugin:1.3:incremental-build (execution: default, phase: validate)

These errors are due to an incompatibily between the Maven plugins used by Nuxeo and Eclipse Indigo. You can solve this by overriding the `org/nuxeo/nuxeo-ecm/5.4.1/nuxeo-ecm-5.4.1.pom` file from your repository : https://gist.github.com/1044678