    <<< Back to [[Final soa model design]]

## AXXX - sanity check of consumed soa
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