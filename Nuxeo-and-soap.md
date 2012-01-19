## Current usage of SOAP in Nuxeo Platform

In current version of Nuxeo Platform we expose very few features via SOAP/WSDL.

The main Web Service API (Content Automation) is exposed via JAX-RS with a JSON Marshaling and does not provide any SOAP binding, nor a WSDL contract.

## Identified problems with SOAP / WSDL

The fact that our main WebService API does not use SOAP is tied to our bad experiences with WSDL/SOAP related technologies.


I try in this section to summarize the issues we faced so far.

My goal is not to flam on SOAP technologies but more to share our small experience and get some feedback.


### Interoperability

Oddly enough, this is probably the point where we where the most disappointed with SOAP/WSDL technologies.

#### Issues when calling Java WebServices from the .Net world

.Net shops are from far the clients that ask the most for WebService, probably because of the good tooling integrated by default in their IDE.

Unfortunately we experience several compatibilities issues when doing this.

Of course there are types mapping issues, but for example we experienced "stupid" restriction like : the .Net client can only all methods that have not more that one parameter.

This was indeed a documented limitation in MSDN (I think it was when using JAX-RPC via JBossWS on the server side).

#### Issues in the java world because of small differences in the JAX-WS version

We very recently had to integrate Nuxeo with a BPM engine from IBM.

This BPM engine used a slightly higher version of JAX-WS than us (XXX vs YYY) but it was enough for breaking the interop.

So we upgraded the JAX-WS stack : 

 - creating a backward compatibility issue 

 - adding the requirement to add lib in the JVM endorsed directory because of XML parser version mismatch with the one in JDK 6

#### Usage of Scripting languages

Most scripting languages like JavaScript or python are not very welcome in the SOAP World.
At least tooling is usually not very good and performance overhead is significant.

For example CMIS stack now proposes a browser-binding transport that is based on JSON/REST rather than SOAP.


To summarize, almost every time we had to do interoperability with SOAP (with JS, Java, .Net) we experienced issues.

So the promise for transparent interoperability via SOAP stack is not verified, at least for the tests we did 


### binary streams 

Nuxeo being an ECM platform a lot of our APIs use binary streams as input parameter or return value.

There is nothing we can do against this.

In the context of SOAP, this is not that easy to manage.

We tried several solutions.

#### Brutal base64 encoding

This is probably the simplest and most compatible solution.

This is also a real pain :

 - from the network efficiency point of view

 - from the XML stack point of view (this can simply crash the JVM memory depending the SOAP XML parsing implementation)

#### Return REST GET urls via SOAP

For return streams, we have the simple solution to return a download url.

This works quite well but :

 - it breaks the "magic soap proxy" paradigm : client has to manage by hand a download with authentication 

 - it does not work for input parameters
   (usually we can not expect the client to also be an http server)

NB : For input parameter we can think about doing a separated upload that returns a token that is then used as parameter ...

#### MTOM

MTOM is probably the only standard solution for this, but it seems to create a lot of incompatibility issues.


### Security

In the context of Nuxeo we need to manage authentication and security.

Although there are standard like WS-Security it comes with impacting requirements :

 - on the server side WS stack (that may be provided by the app server)

 - on the client side

A classic workaround is to simply proxy (filter) soap call, but in the context of Nuxeo it is not enough since we don't only need check access credential to the method exposed in WS but we need to do it depending on the parameters (data level security issue that is classic in ECM context).

Currently we have 2 solutions inside Nuxeo :

#### Token (Session) management

The user is required to call a first method with his credentials as parameters and he will receive a Token as response.
He then needs to include the token as parameter of each call.

It does work independently from the WS stack and client, but this approach has several drawbacks :

 - API is ugly

 - it breaks the basic principle of Stateless WS (since we need to maintain state on the server side)

#### WS Security Hack

For CMIS we have a kind of WS Security where we do pre-parse the SOAP Envelope to extract the credentials and put them in a context that is accessible from the application layer that will then manage Security context initialization.

This does work, but this is clearly not the best solution.

### Environment portability

Usually you write the code in a development environment : this means the SOAP proxy are generated against a test server.
So you need to be able to change the target server url without rebuilding everything.

We had isse when using JAX-WS / Metro wwhen trying to change the protocol from http to https : we had to use reflection to change the fields inside the generated proxy code.

This may be very specific to a bug in the Metro stack we use by default, but this an other example of the bad experiences we had with WSDL.

### Dynamic API

The whole point of Nuxeo services is to be extensible.
This means I can very easily expose a new Operation or Chain as a service, part of this can be done from within Studio and be exposed without any server restart.

As a first step, this is an issue if we use a "generate WSDL and binding on startup" as we currently do with Metro or JBossWS.

But more generally it is a problem to expose a dynamic model via a stack that statically WSDL and Client stub.

for this I can see 2 different approaches :

#### Invoke pattern

We could build a static and generic WSDL/SOAP endpoint that supports the "invoke" model.

This would work, but we loose an interesting part of SOAP/WSDL stack : the fact that you can have a meaningful and typesafe stub to access the service.

#### On demand WSDL generation

We could generate on demand WSDL, but of course we still have the issue about the stub that needs to be rebuild each time.


## SOAP anyway ?

As you can see, we have several issues with SOAP and WSDL :

 - may be because we did not use the right techno stack

 - may be because we did not use the right approach

 - may be because of SOAP itself


Anyway, my goal is to find the least bad solution to have a real support for SOAP in our main Content Automation API :

 - this would make sense in the context of EasySOA
   ( this would help integrations that need to be done in EasySOA )

 - because it does make sense in some context

### Context dependency 

#### Scripting world (JavaScript, Python, Ruby, PHP ...)

From our experience, no one asks for a SOAP binding when using a scripting technology.

They are usually happy with a http/JSON API like Automation.

To improve their experience of the Web Service API we don't need to have a SOAP stack, but rather :

 - make the API simpler and more RESTful

or

 - provide a client lib (what we did in Php, JS and Python)

#### Java World

In the Java world people do ask for SOAP support but as soon as we explain the issues and provide the native java client lib the problems are solved.

#### .Net World

.Net developers are probably the one that really need a SOAP binding.

Even providing a good .Net client lib or a simple RESTful http API won't fulfill their needs.

=> currently .Net is probably the first motivation for exposing Nuxeo Automation API via SOAP


## Possible approache

For now I would say that the less bad solution would be generate WSDL on demand depending on 

 - the set of operations (APIs ) that need to be exposed

 - a parameter on how Blobs should be handled (MTOM vs Urls vs base64)

 - a parameter on how security should be handled (Session vs WS-Security vs http auth)

This also means we must have a endpoint that can handle all the cases.

### Brutal implementation

A fairly brutal approach would be to generate the WSDL with a templating system like Freemarker and implement the EndPoint as a bare Servlet that does XML parsing.

=> looks like a painful road especially for maintenance

### Plug in a really pluggable SOAP stack

CXF seems to be better than Metro for that ???

### Use existing features from Frascati 

I still don't know exactly what Frascati does, but since it seems to be able to dynamically handle Proxy/Endpoint generation from a SCA model, this could be worth checking if this can be reused / extended (even if that means embedding Frascati in Nuxeo).
