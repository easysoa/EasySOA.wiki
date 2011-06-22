## FAQ

#### How can I reset all Nuxeo data?
Simply remove the `nxserver/data` folder from Nuxeo (in the EasySOA package, Nuxeo is filed under the `serviceregistry` folder).

#### FraSCAti doesn't work
* build problem : full build requires frascati dependencies download -> can't change that
* release problem : custom launchers don't work -> replaced by custom distribution by INRIA, TODO end of May patched release

#### Maven doesn't work (FraSCAti, Nuxeo)
 * OutOfMemory errors : increase maven's RAM by adding -Xmx512m either in your mvn.sh/.bat or if in Eclipse (especially with an external installation of maven) in Run configuration > JRE parameters