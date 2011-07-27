## General FAQ

#### How can I reset all Nuxeo data?
Simply remove the `nxserver/data` folder from Nuxeo (in the EasySOA package, Nuxeo is filed under the `serviceregistry` folder).

#### Get all sources
mvn dependency:sources

#### FraSCAti doesn't work
* build problem : full build requires frascati dependencies download -> can't change that
* release problem : custom launchers don't work -> replaced by custom distribution by INRIA, TODO end of May patched release

#### Maven doesn't work (FraSCAti, Nuxeo)
 * OutOfMemory errors : increase maven's RAM by adding -Xmx512m either in your mvn.sh/.bat or if in Eclipse (especially with an external installation of maven) in Run configuration > JRE parameters

#### Maven find errors in Nuxeo POMs

That's because Nuxeo 5.4.1 uses plugins and others that seem not compatible with the latest versions of m2e (0.3.X, 1.X). To solve it, you juste have to import our hacked plugins/nuxeo-ecm project in your Eclipse workspace, and if necessary click on "Maven > Update project configuration". Alternatively you can revert to an older version of m2e by adding this repository to the Eclipse sites: http://m2eclipse.sonatype.org/sites/m2e (The 0.2.1 version should fit).

These hacks won't be necessary anymore when EasySOA there will be a compatible version of Nuxeo.



## Nuxeo JSF FAQ

#### string concatenation in EL (Expression Language) ####
It is not done by "+" but by either by putting them along each other in an EL expression, [using `<c:set var="s" value="${s1} ${s2}"/>` beforehand] (http://stackoverflow.com/questions/296398/concatenate-strings-in-jsp-el), or defining a [custom concat() function] (http://stackoverflow.com/questions/2192759/concatenate-strings-in-jsf-jsp-el-and-javascript).