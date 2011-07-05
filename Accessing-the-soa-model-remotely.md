## EasySOA API

For the moment, the custom API is used to create or update all document types specific to the registry (Appli Impls, APIs, Services). It is located at:

    http://localhost:8080/nuxeo/site/easysoa

The way this API works is very close to the [[Notifications]] system. Visit http://localhost:8080/nuxeo/site/easysoa to get information on how to use it.

### Exemples

`TODO`

## Content Automation API

Nuxeo has a standard API that allows - among others - to make queries and browse the repository. Documentation is available on [[the Nuxeo wiki|https://doc.nuxeo.com/display/NXDOC/REST+API]].

    http://localhost:8080/nuxeo/site/automation

## Manipulating the model remotely

For the architecture,

The easiest way is basically to send HTTP requests to Nuxeo, as in [NotificationTestCase] (https://github.com/easysoa/easysoa-model-demo/blob/master/plugins/easysoa-model-demo-rest/src/test/java/org/easysoa/test/rest/tools/NotificationTestCase.java)

* either by using the EasySOA REST API (alpha) to create Service, API or AppliImpl objects. We provide [a helper : RestNotificationFactory] (https://github.com/easysoa/easysoa-model-demo/blob/master/plugins/easysoa-model-demo-rest/src/test/java/org/easysoa/test/rest/tools/notification/RestNotificationFactory.java)
* or outside this perimeter (ex. queries), the Nuxeo Content Automation API. Nuxeo provides a comprehensive Java client, we provide [a helper : AutomationHelper] (https://github.com/easysoa/easysoa-model-demo/blob/master/plugins/easysoa-model-demo-rest/src/test/java/org/easysoa/test/rest/tools/automation/AutomationHelper.java)
