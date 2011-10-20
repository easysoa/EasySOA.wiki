* document types : see in [OSGI-INF/CoreExtensions.xml] (http://explorer.nuxeo.org/nuxeo/site/distribution/current/viewComponent/org.nuxeo.ecm.core.CoreExtensions) in nuxeo-core-xxx.jar in $NUXEO_HOME/nxserver/bundles
* [query reference & examples] (https://doc.nuxeo.com/display/NXDOC/NXQL)
* bundles, components & contributions : see [Nuxeo Explorer] (http://explorer.nuxeo.org/nuxeo/site/distribution/current)
* [javadoc] (http://community.nuxeo.com/api/nuxeo/5.4/javadoc)

## Enabling remote debugging

Open `bin/nuxeo.conf` and uncomment the "DEBUGGING" options line:

            # Sample JPDA settings for remote socket debugging
            JAVA_OPTS=$JAVA_OPTS -Xdebug -Xrunjdwp:transport=dt_socket,address=8787,server=y,suspend=n

You can switch `suspend=n` to `suspend=y` if you want to monitor Nuxeo right from the start (Java will wait for you to connect with Eclipse before to start Nuxeo).