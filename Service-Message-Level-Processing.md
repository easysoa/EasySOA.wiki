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

At the moment, there is a problem using JAX-WS in FraSCAti : A lot of JAX-WS annotation are not fully supported by FraSCAti, most of the time simply ignored (See Issue 23).


