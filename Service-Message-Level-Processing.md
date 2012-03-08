**DRAFT**

Service message level processing

Two main functions : 

- Data extraction to have informations about the protocol (SOAP, HTTP ...) and to get the message content.
- Data Set-up to have transversal services like security, message replaying ...

Three Methods / Solutions

- Proxy wrapper : The Http discovery proxy act as a proxy wrapper.

- FraSCAti intents : An intent can be plugged on a SCA component.

- CXF interceptors : Using CXF Provider / Dispatcher api. With this API, we could create dynamic HTTP clients / servers for REST and especially for SOAP protocols.

At the moment, there is a problem using JAX-WS in FraSCAti : A lot of JAX-WS annotation are not fully supported by FraSCAti, most of the time simply ignored.


