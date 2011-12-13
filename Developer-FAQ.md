## General FAQ

#### How can I reset all Nuxeo data?
Simply remove the `nxserver/data` folder from Nuxeo (in the EasySOA package, Nuxeo is filed under the `serviceregistry` folder).

#### FraSCAti doesn't work
* build problem : full build requires frascati dependencies download -> can't change that
* release problem : custom launchers don't work -> replaced by custom distribution by INRIA, TODO end of May patched release


## Maven FAQ

#### Get all sources
mvn dependency:sources

#### Launch a single test
mvn -Dtest=*MyClassName install

#### Fork tests
In the surefire plugin conf, set forkMode to "always". To debug forked tests, add -Dmaven.surefire.debug="-Xdebug -Xrunjdwp:transport=dt_socket,server=y,suspend=y,address=8000 -Xnoagent" to the mvn command line.

#### Maven doesn't work (FraSCAti, Nuxeo)
 * OutOfMemory errors : increase maven's RAM by adding -Xmx512m either in your mvn.sh/.bat or in the MAVEN_OPTS env var or if in Eclipse (especially with an external installation of maven) in Run configuration > JRE parameters

#### Maven find errors in Nuxeo POMs

That's because Nuxeo uses plugins and others that seem not compatible with the latest versions of m2e (0.3.X, 1.X). To solve it, you juste have to import our hacked plugins/nuxeo-ecm project in your Eclipse workspace, and if necessary click on "Maven > Update project configuration". Alternatively you can revert to an older version of m2e by adding this repository to the Eclipse sites: http://m2eclipse.sonatype.org/sites/m2e (The 0.2.1 version should fit).

These hacks won't be necessary anymore when EasySOA there will be a compatible version of Nuxeo.

#### Maven won't install a project before building the next one

The **assembly:assembly** goal can induce a lot of troubles in the build process, since it leads to start a new global build. This goal is actully deprecated by Maven ; if you get the latest updates from the repository, this has now recently been replaced for an **assembly:single** goal in EasySOA.

## Nuxeo JSF FAQ

#### string concatenation in EL (Expression Language) ####
It is not done by "+" but by either by putting them along each other in an EL expression, [using `<c:set var="s" value="${s1} ${s2}"/>` beforehand] (http://stackoverflow.com/questions/296398/concatenate-strings-in-jsp-el), or defining a [custom concat() function] (http://stackoverflow.com/questions/2192759/concatenate-strings-in-jsf-jsp-el-and-javascript).

## JAX RS

### REST HOWTO
* How to return collections in jaxrs / jaxb / cxf (without going to Spring conf) : create a strong-typed collection class ex. ExchangeRecordCollection
See http://dhruba.name/2008/12/08/rest-service-example-using-cxf-22-jax-rs-10-jaxb-and-spring/#comment-781
NB. resteasy provides additional non-standard annotations for that : @Wrapped http://stackoverflow.com/questions/6192389/root-element-name-in-collections-returned-by-resteasy
 
* How to handle a reference to another object not as an object but as its id : XmlJavaTypeAdapter
See http://docs.oracle.com/javase/6/docs/api/javax/xml/bind/annotation/adapters/XmlJavaTypeAdapter.html

* How to automatically convert java objects to JSON with a JAX RS service : Some annotation need to ba added on the method :

```
@GET
@Path("/getExchangeRecordStorelist")
@Produces({MediaType.APPLICATION_JSON, MediaType.APPLICATION_XML})
public StoreCollection getExchangeRecordStorelist() { ...
```

@Produces to tell that the returned type can be a json string. The returned java object, here StoreCollection must have some annotations :

```
@XmlRootElement
public class StoreCollection {

    private Collection<ExchangeRecordStore> stores;
    ...
    @XmlElement(name="ExchangeRecordStore")
    @XmlElementWrapper(name="stores")
    public Collection<ExchangeRecordStore> getStores() {
        return stores;
    }
}
```
