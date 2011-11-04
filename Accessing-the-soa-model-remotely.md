## Available APIs and clients

### EasySOA Discovery API (Alpha)

This custom REST API is used to create or update documents that are specific to the registry (Appli Impls, APIs, Services).

* **Using the Discovery API Library**: If your client is made in Java, the most simple way to use the API is through our stand-alone library, which is [documented here](https://github.com/easysoa/EasySOA/tree/master/easysoa-registry/easysoa-registry-api).
* **Using directly the Discovery REST API**: It is located at http://localhost:8080/nuxeo/site/easysoa. More information on [[Discovery API Documentation]].

This API is under development, so it may change in the future, and will address a growing list of needs.

### Content Automation API

Nuxeo has a standard REST API that easily allows extensive use of its features, like making queries and browsing the repository. Documentation is available on [[the Nuxeo wiki|https://doc.nuxeo.com/display/NXDOC/REST+API]].

    http://localhost:8080/nuxeo/site/automation

* Nuxeo provides a comprehensive Java client, on top of which we provide [a helper : AutomationHelper] (https://github.com/easysoa/EasySOA/tree/master/easysoa-registry/easysoa-registry-rest/src/test/java/org/easysoa/test/rest/tools/automation/AutomationHelper.java)
* Nuxeo also provides a [python client library](http://doc.nuxeo.com/display/NXDOC/REST+API) - [samples](http://blogs.nuxeo.com/fermigier/2010/08/a-sample-python-library-for-the-nuxeo-content-automation-jsonrpc-api.html)
* We also provide a few [node.js](http://nodejs.org) [samples](https://github.com/easysoa/easysoa-incubation-node/tree/master/nuxeo)

**Using custom Content Automation operation chains**

You can use Nuxeo Studio to [design a custom Content Automation operation chain](http://doc.nuxeo.com/display/Studio/Use+Content+Automation) that will access and modify your SOA model and hook it behind a UI button.

We plan to do that for a few interesting uses, so your ideas are welcome !

### CMIS API
Nuxeo implements the CMIS API, which is a standard in the content management solution industry to foster interoperability between applications. It roughly involves ATOM PUB-like XML and POSTs. It may be a good choice if you're using a CMIS-compatible client such as Drupal and want to browse EasySOA content (and further document mashupping) from there.

**The CMIS REST API**

This is a generic document-oriented API standard.
Here are a few CMIS client APIs : [Apache Chemistry](http://chemistry.apache.org/java/developing/client/dev-client-overview.html), others [in java](http://stackoverflow.com/questions/2909729/what-java-cmis-client-library-should-i-use) and [more](http://blog.exoplatform.org/2010/02/18/list-of-cmis-clients/).

**Using a CMIS client**

Here are a few CMIS clients : [online](http://cmis.sensenet.com/Home/SimpleCMISClient), on [google code](http://www.cmswire.com/cms/enterprise-cms/hiking-through-cmis-repos-with-cmis-explorer-004027.php) and [more](http://blog.exoplatform.org/2010/02/18/list-of-cmis-clients/).
