    <<< Back to [[Final soa model design]]

## Summary

* **Requirements**
  * <a href="#wiki-1">Introduction</a>
  * <a href="#wiki-2">User story</a>
  * <a href="#wiki-3">UI requirements</a>
  * <a href="#wiki-4">Model requirements</a>
* <a href="#wiki-5">Model interactions</a>
* <a href="#wiki-6">XXXs: Missing information</a>
* <a href="#wiki-7">(Draft)</a>

## <a name="1"></a>Introduction

* **Role involved:** SOA Architect, Administrator, Developer
* **Goals**
  * Be able to know when services I use but have no control over change
  * **(XXX1: What about the other way?)**
* **Features**
  * Cartography of the SOA: dependency relations with external services
  * WSDL validation TODO
  
## <a name="2"></a>User story

TODO
  
## <a name="3"></a>UI requirements

TODO

## <a name="4"></a>Model requirements

TODO

## <a name="5"></a>Model interactions

TODO

## <a name="6"></a>XXXs: Missing information

* **XXX1:** When my own web services change in production, do we need the capability to notify users of these services?

## <a name="7"></a>Draft: AXXX - sanity check of consumed soa

As an SOA architect or operator,
* I want to compare how my own unchanged SOA is linked with and behaves with an external, unknown SOA to be sanitized, so that I can detect changes in link and behaviour
   * *(sanity check ("validation") dashboard ; in 0.4, see wiki doc)*
* I want to be notified when a service definition (WSDL) changes on an external provider's endpoint, so I can ask its provider about it (in nuxeo or not) or patch my code (possibly in a proxy)

As a test maintainer,
* I want to be notified when a functional test involving a given external endpoint fails...

=> after auto sanity check, notify (send a link to the report saved in nuxeo to) of errors (to be found in the report) interested people (**model** : link to owners of endpoint or tests...), jenkins-like

As an SOA architect or operator,
* I want to schedule an auto sanity check, so level of SOA sanity will be maintained over time
   * => **UI** to control web discovery recording done by dedicated filter
