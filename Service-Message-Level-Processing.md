**DRAFT**

Service message level processing

Two main functions : 

- Data extraction to have informations about the protocol (SOAP, HTTP ...) and to get the message content.
- Setup of this extraction and on it transversal services, such as making it compatible with a previous version, security, message replaying ...

Three Methods / Solutions

- Proxy wrapper : The Http discovery proxy act as a proxy wrapper.
TODO tunnel != http proxy, ref monit

- FraSCAti intents : An intent can be plugged on a SCA component.
TODO ex. UML activity diagram tracer

- CXF interceptors / JAXWS handlers : Using CXF Provider / Dispatcher api. With this API, we could create dynamic HTTP clients / servers for REST and especially for SOAP protocols.

TODO refs & also @handlerchain

JAXWS @HandlerChain annotation allows to configure JAXWS Handlers, which in CXF are CXF interceptors.
See this tutorial : http://www.jroller.com/gmazza/entry/jaxws_handler_tutorial

A simple example of provider/dispatcher API in a test. See https://github.com/easysoa/EasySOA/blob/2983e8869e6d5307637facfdfe4f5f15c17a1b2b/easysoa-proxy/easysoa-proxy-core/easysoa-proxy-core-httpdiscoveryproxy/src/test/java/org/easysoa/cxf/CxfProviderDispatcherTest.java

At the moment, there is a problem using JAX-WS in FraSCAti : A lot of JAX-WS annotation are not fully supported by FraSCAti, most of the time simply ignored (see https://github.com/easysoa/EasySOA/issues/23).


