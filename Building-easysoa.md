# Building EasySOA

## Prerequisites
TODO see https://github.com/easysoa/EasySOA/wiki/Releasing-EasySOA and https://github.com/easysoa/EasySOA/wiki/Development-Environment


## Building dependencies

### FraSCAti
For now building FraSCAti is required to have its latest development version. We'll try to make this part easier or even remove it.

FAQ problems compiling frascati (such as blocks on downloading maven dependency tree)

* frascati is incompatible with Maven 3, use the latest Maven 2.x instead


#### FraSCAti doesn't work
* build problem : full build requires frascati dependencies download -> can't change that
* release problem : custom launchers don't work -> replaced by custom distribution by INRIA, TODO end of May patched release

TODO put here FraSCAti build info from https://github.com/easysoa/EasySOA/wiki/Releasing-EasySOA

TODO put here workarounds from https://github.com/easysoa/EasySOA/issues/80

### Nuxeo
You don't have to build Nuxeo, we rely on its latest release. We'll try to stay this way, even if we'll try to upgrade to depending on the latest development version.


## Building

### Without tests
First whithout tests, so it's speedier and focuses on getting all dependencies :
```mvn -Dmaven.test.skip=true clean install```

When you're sure you're up-to-date on all the dependencies, you can speed it up by going offline using the -o option :
```mvn -o -Dmaven.test.skip=true clean install```

### With all tests
**CAUTION currently broken** because of 

At the root do :
```mvn clean install```

### Running and debugging an individual test :
The easiest is to start the test from within Eclipse.

However it may not work in Windows because of the classpath being too long. In this case, use maven to start it, including in debug mode, as below.

Go in the test's project directory, ex.
```cd easysoa-proxy/easysoa-proxy-core/easysoa-proxy-core-httpdiscoveryproxy```

And use the -Dtest option, ex.
```mvn -Dtest=*FullMockedDiscovery* clean install```

Or to start it in debug mode :
See "debug forker tests" in the FAQ below.


## Build FAQ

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
