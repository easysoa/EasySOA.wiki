## Testing in EasySOA Core / Nuxeo
To test Nuxeo developments, there must be a runnning Nuxeo server, or at least part of it. There are several ways :

* like in [SCAImportTest] (https://github.com/easysoa/easysoa-model-demo/blob/master/plugins/easysoa-model-demo-core/src/test/java/org/easysoa/sca/SCAImportTest.java), use a custom JUnit Feature and configure it using annotations. More at http://doc.nuxeo.com/display/CORG/Unit+Testing
* (older, obsolete) like in org.nuxeo.ecm.core.storage.sql.SQLRepositoryTestCase, extend org.nuxeo.runtime.test.NXRuntimeTestCase and use the deployBundle, deployContrib methods & others to set up the appropriate Nuxeo runtime


## FAQ

#### How can I reset all Nuxeo data?
Simply remove the `nxserver/data` folder from Nuxeo (in the EasySOA package, Nuxeo is filed under the `serviceregistry` folder).

#### FraSCAti doesn't work
* build problem : full build requires frascati dependencies download -> can't change that
* release problem : custom launchers don't work -> replaced by custom distribution by INRIA, TODO end of May patched release

#### Maven doesn't work (FraSCAti, Nuxeo)
 * OutOfMemory errors : increase maven's RAM by adding -Xmx512m either in your mvn.sh/.bat or if in Eclipse (especially with an external installation of maven) in Run configuration > JRE parameters