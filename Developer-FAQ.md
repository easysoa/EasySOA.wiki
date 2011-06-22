## Testing in EasySOA Core / Nuxeo
To test Nuxeo developments, there must be a runnning Nuxeo server, or at least part of it. There are several ways :

### Embedded Nuxeo using custom Feature annotations ###
Use a custom JUnit Feature and configure it using annotations. Available features :

* EasySOAFeature : adds EasySOA bundle & document types to CoreFeature. Example : [SCAImportTest] (https://github.com/easysoa/easysoa-model-demo/blob/master/plugins/easysoa-model-demo-core/src/test/java/org/easysoa/sca/SCAImportTest.java)
* EasySOAServerFeature : adds a Jetty HTTP server. Example (still in the works, also adds custom vocabulary) : [VocabulariesTest] (https://github.com/easysoa/easysoa-model-demo/blob/master/plugins/easysoa-model-demo-core/src/test/java/org/easysoa/tests/VocabulariesTest.java)
* original Nuxeo Features : RuntimeFeature (bare runtime), CoreFeature (adds base document API). More at http://doc.nuxeo.com/display/CORG/Unit+Testing

### (older, obsolete) Embedded Nuxeo using helpers ###
Extend org.nuxeo.runtime.test.NXRuntimeTestCase and use the deployBundle, deployContrib methods & others to set up the appropriate Nuxeo runtime. Example : see org.nuxeo.ecm.core.storage.sql.SQLRepositoryTestCase


## Nuxeo base quick reference
* document types : see in OSGI-INF/CoreExtensions.xml in nuxeo-core-xxx.jar in nxserver/bundles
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