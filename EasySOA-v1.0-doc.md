## Summary

1. [Prerequisites](#wiki-1)
2. [Setup](#wiki-2)
  1. [Installing it](#wiki-21)
  2. [Browser configuration](#wiki-22)
3. [Running it](#wiki-3)
4. [Troubleshooting](#wiki-4)

## <a name="1" />Prerequisites

* **Java JDK 6** (use the one from Sun). Make sure the **JAVA_HOME** variable is set to your Java install directory.
* (for Discovery by Browsing) [node.js](http://www.nodejs.org/download/) 0.8.3 ([for Windows](http://nodejs.org/dist/v0.8.3/node-v0.8.3-x86.msi), [for Mac]](http://nodejs.org/dist/v0.8.3/node-v0.8.3.pkg), [source code](http://nodejs.org/dist/v0.8.3/node-v0.8.3.tar.gz))

## <a name="2" />Setup

### <a name="21" />Installing it

Get the EasySOA Registry 1.0 archive on [the official website](http://www.easysoa.org/welcome/download/), then unzip it anywhere.

If you're a developer and want to use the [[Java source code Discovery Maven plugin|Parsing Java source code]], copy the contents of the *easysoa-discovery-code-mavenplugin/m2_repo* in your local Maven repository (usually below your home directory in .m2/repository ).

Note that EasySOA Registry comprises the core collaborative SOA - Business registry, with "collaborative documentation" and "portal" ([[indicators|Service indicators]], [[matching|Matching dashboard]], [[business monitoring|Endpoint state indicators]], [[browsing|Service browsing]]) user interfaces for collaborative documentation. Its release also provides [[Discovery by Browsing]] and the [[Java source code Discovery plugin|Parsing Java source code]].

Other EasySOA 1.0 components are released independently and are available :
* EasySOA Light - FraSCAti Studio (script & deploy service orchestrations fully in the Cloud) from *OW2 FraSCAti* ([website](http://frascati.ow2.org), [source](websvn.ow2.org/listing.php?repname=frascati&path=%2Ftrunk%2Ffrascati%2Ffrascati-studio))
* EasySOA Light - EasySOA Proxy (HTTP Mining features) from the [[demo 0.4|Demo-v0.4-doc]]
* EasySOA Integration - Eclipse JWT export to EasySOA (and EMF to CMIS export framework) from Eclipse JWT ([website](http://www.eclipse.org/jwt), [documentation](http://wiki.eclipse.org/JWT_ECM_Sync), [source](http://dev.eclipse.org/svnroot/soa/org.eclipse.jwt/branches/ecm_support/)) and the [Scarbo 2](http://scarbo.ow2.org) SOA-consistent BPM solution
* EasySOA Integration - [Talend ESB](http://www.talend.com/resource/esb.html) and notably [Talend Service Activity Monitoring (SAM)](https://help.talend.com/pages/viewpage.action?pageId=9316433) component
* EasySOA Integration - [OW2 Jasmine](http://jasmine.ow2.org) monitoring solution (and the [EasySOA Jasmine adapter](https://github.com/easysoa/EasySOA-Incubation/tree/master/easysoa-samples/easysoa-samples-axxx/adapter-prototype) for the AXXX Use Case)
* samples - [[AXXX Use Case]] ([source](https://github.com/easysoa/EasySOA-Incubation/tree/master/easysoa-samples/easysoa-samples-axxx/))
* samples - PureAirFlowers, SmartTravel, Airport and EventPAFGlue samples from the [[demo 0.4|Demo-v0.4-doc]]

### <a name="22" />Browser configuration

You have to set a specific HTTP proxy for your browser if you want to use Discovery by Browsing in HTTP Proxy mode (otherwise the Bookmarklet model is still available). This proxy si the port 8081 of the machine where you've installed Discovery by Browsing, for instance if it's on your own computer : `http://127.0.0.1:8081`, like below (in which case you have to remove any proxy exception, such as *localhost* or *127.0.0.1*).

[[FirefoxProxy.png]]

## <a name="3" />Running it

* **Start** EasySOA Registry by going in the *nuxeo-cap-5.7-I20130111_0115-tomcat/bin* directory and running `Start Nuxeo.bat` on Windows, `./nuxeoctl start` on Linux. Its collaborative documentation user interface is at http://127.0.0.1:8080/nuxeo . Its dedicated "service portal" user interfaces are at http://127.0.0.1:8080/nuxeo/site/easysoa . Default user/password is Administrator/Administrator.
* **Start** Discovery by Browsing (requires EasySOA Registry) by going in the *easysoa-discovery-browsing* directory and running `start-web.bat` on Windows, `./start-web.sh` on Linux. Its user interface is at http://127.0.0.1:8083 .
* **Reset** all data by deleting the *serviceRegistry/nxserver/data* folder once it is stopped.

## <a name="troubleshooting"></a>Troubleshooting

Here are the most frequent problems you can get while using EasySOA. If your problem is not here, feel free to [create an issue](https://github.com/easysoa/EasySOA/issues).

### Discovery by browsing

##### The browser doesn't seem to use the proxy

Check your browser configuration for proxy exclusions, ex. 'localhost, 127.0.0.1': you need to remove all of these.

If you are using the Chrome browser, you can also try to run : `chromium-browser --proxy-server="127.0.0.1:8081" --proxy-bypass-list=""`. It will launch the browser with the right configuration.

### Service registry

##### The dashboard fails with "403 error" or "500 error"

* "500 error": just restart it, it's a known Nuxeo bug ([NXP-7663](https://jira.nuxeo.com/browse/NXP-7663): "InvalidReferenceException: Expression lang is undefined on line 2, column 23 in dynamic-translations.ftl" , due to unsafe threading)
* "403 error": we're not sure yet why it happens, but disabling the proxy can help.

##### Nuxeo doesn't restart at the end of the wizard

Restart manually after setting in bin/nuxeo.conf the property: *nuxeo.wizard.done=true*

##### Buggy WSDLs
Buggy WSDLs, such as having bad XML, no version and / or containing no service endpoint, are in EasySOA Core the cause of 1. strange api or service names or wsdl and 2. validation failure, and in logs "failed to lock database, timeout" errors. To solve it, remove them all.

##### Talend AirportService WSDL validation fails
This is due to a hack to cope with an alpha Talend ESB runtime that didn't provide detailed WSDL types. This doesn't happen when using official Talend ESB releases.

### EasySOA Light

##### When using a service, I get an "Error code 0"

Something has not been properly launched, probably because a server wasn't ready yet before to start the next one (your computer was slower than expected!). Take a look at the log files to see which server failed, and launch it manually (each server has a `start-xxx.sh` and `.bat` script).