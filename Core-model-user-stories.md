# Core model user stories

    <<< Back to [[Final soa model design]]

## Summary

* [Smart Travel scenario](#wiki-smarttravel)

## <a name="smarttravel"></a> EasySOA Integration: Smart Travel scenario

**Goal**: To design, implement and deploy a new "Smart Travel" application made from scratch. This is done by the intervention of 3 types of users: the Business architect, the Technical architect, and the Developer. Here, we simplify the process by assuming a basic V-model over one iteration.

### 1. Business architect ![](https://github.com/easysoa/EasySOA/wiki/img/model/icondesign.png)

* He designs the application process thanks to a BPMN tool.
* From EasySOA/Eclipse, he lays down what is needed to start working on this application:
  * He creates new **Project**, and within it adds a "Smart Travel" **Requirements** node called "Smart Travel Requirements".
  * He attaches the generated BPMN file and possibly more documentation to the **Requirements**.

### 2. Technical architect ![](https://github.com/easysoa/EasySOA/wiki/img/model/icondesign.png)

* Once assigned to the "Smart Travel" **Requirements**, he downloads the BPMN schema and use it to create an SCA application.
* From EasySOA/Eclipse, browses to the **Requirements**, then imports the SCA composite as a new **System**, called "Smart Travel application".
  * During the import, the file is not only stored under **Requirements**, but also parsed to construct some **Services**:
     * CreateSummary (**Provider**: "MyCompany"; depends on WeatherService, TranslationService, ExchangeRate)
     * WeatherService (**Provider**: "External")
     * TranslationService (**Provider**: "External")
     * ExchangeRate (**Provider**: "External")
* For every service that has to be implemented (i.e. that have "MyCompany" as **Provider**), some **SLR** are specified, and more documentation (technical specifications, expected WSDL...) can be attached.
* The <u>design</u> phase is over, the design documents are versioned as a whole.

### 3. Developer (1/2) ![](https://github.com/easysoa/EasySOA/wiki/img/model/iconimpl.png)

* Once assigned to the "Smart Travel" **Requirements**, the developer can work on the implementation: from EasySOA/Eclipse, he defines a new "Smart Travel Impl" **Deliverable** that implements the CreateSummary **Service** (in its V1), then develops it.
* The <u>implementation</u> phase is over, the deliverable is version-ed.

### 4. Developer (2/2) ![](https://github.com/easysoa/EasySOA/wiki/img/model/icondepl.png)

*(We assume that EasySOA doesn't provide any management of the deployment process)*

* In order to set up an integration environment, the developer starts by actually deploying the "Smart Travel Impl" **Deliverable** using the technologies of his choice.
* In order to keep EasySOA in sync with the deployed app, he creates a new "Integration" **Environment**.
* He adds "Smart Travel Impl" to this environment, and specifies the parameters that have been given to the "Deployment recipe", in order for EasySOA to compute the SmartTravel **Service** expected **Endpoint**.
  * EasySOA checks that the **Service** is indeed made available at this **Endpoint**.
  * EasySOA also checks for the 3 SmartTravel **Service**'s dependencies: as they're considered "External", it will only check their presence by testing their URL *(XXX stored where?)*
* The <u>deployment</u> phase is over, the environment is version-ed.



## smarttravel - monitoring
As an integration tester,
* I want an integration endpoint without sla (& monitoring), so that I'll pay it less
   * => **model** allow it

As a production deployer of a cheap smarttravel reseller,
* I want an integration endpoint with cheap / low performance sla, so that I'll pay it less
* I want a monitoring loop that provides slm allowing me to check that this sla is met, so that I'm sure I get enough out of my money

As a production deployer of a high-end smarttravel reseller,
* I want an integration endpoint with high performance sla, so that my high-end customers will be happy
* I want a monitoring loop that provides slm allowing me to check that this sla is met, so that I'm sure my customers won't be angry

=> **model** allow several endpoints with different sla (& slm)

=> **TODO Q EasiFab** how does Design SLR map to Deployment SLA ?? (manual, rules, at what time...)


## (DONE) AXXX - SOA audit
As a subcontracted SOA analyst / architect,
* I want to mine the information system of the entreprise that pays me to discover services (their artifacts, how they are designed & work), so that I can get a full picture of its SOA
* I want to export it, so that I can provide in a single go the whole picture I made of the SOA to the company that pays me

*(discovery then export ; in 0.3, see wiki doc)*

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

## (LATER) AXXX (rather Improve or CXXXXX) - CI / quality check of SOA
As an SOA application development manager,
* I want metrics of evolution of my SOA developments / sonar on the perimeter of SOA API, impl, deps, tests... (sonar projected on (easy)soa), so I can improve (code) quality & functional perimeter (bdd) of my soa
   * => **model** "provider" has links to dev / test team & leader, in addition to design & operation teams & leaders (& way of contact : information ex. address, auto notification ex. email or mailing list)

## AXXX (rather EasiFab or CXXXXX) - requirements check
As an SOA business architect / "product owner",
* I want to check whether everything expected has been done (developed / tested? / deployed ??) and possibly metrics on its progress, so that I know what remains to do to meet the SOA requirements
* and up to SLA requirements
   * => manual process of informal requirements checking
   * => vs auto checking : wsdl or more, ex that it is a SOAP endpoint or that delivered / deployed workflows match the Design phase partioning between platforms...
* I want to be notified of ...

As a provider impl's development team member,
* I want to be notified of ... if my impl doesn't meet requirements, so that I can patch it

As a platform operator,
* I want to be notified of ... if my platform (monitoring-emitted SOA-level SLA events) doesn't meet requirements, so that I can improve it

=> requirements / expectations architecture

### requirements / expectations architecture *TODO elsewhere ?*
**expectations are rules** put in design phase (resp. impl or depl...), automated / using defaults / profiles or not, and checked later :
* in depl (warning to be approved if any consumption without exchange in a given / all test),
* impl (warning to be approved if any consumption without provider injection),
* or even design (no consumption without provider set)

**they come from :**
* model (consumer to provider link),
* additional model in formal requirements (workflow, sca ??),
* actual rules / dedicated expectations module

**they are checked by different archi components for each of :**
* (for design stuff ?) when anything changes in the model, including additional / requirements
* (for impl stuff ?) after / in CI (Jenkins) or scheduled sanity check (Nuxeo)
* (for runtime stuff !) reactively in MonitoringProxy / Jasmine and evaluated state updated to EasySOA


## CXXXXX - conf & deployment

### props :
*(test)* As a developer, I want to 

As an architect,
* I want to let EasySOA tell my generic Java SOA runtime which service to use by each service consumer, so that I can use EasySOA as an easily accessible reference when I want to know which uses which, as well as being able to get benefits of EasySOA tunnel proxy (test with various simulation tools & scenarii, monitoring discovery / sla / service subscriber events)
* I want to tell EasySOA which uses which easily using available info (discovery, property import + transformation)
* I want EasySOA to provide this info as a property file to my SOA platform easily

* => EasySOA 1. generates it (see prototype), 2. LATER deploys it (ex. as maven dep, using "copy deps" server)
* => alternate solution : EasySOA uses as its reference an SCM-stored property file (manually maintained, or generated devtool-side) known by its URL

### online props :
As a deployer / debugger having to quickly deploy a patch on a production version,
* I want to provide this information to my generic Java SOA runtime in an online manner, so that I can change this configuration without having to redeploy everything (maven deps)
* I want a simple Java client providing these properties using HTTP, so that I can easily integrate deployed HTTP props in my Java SOA

* => TODO Q CXXXXX why can't they redeploy only the jar ? Props granularity (only one or more) ?? Use also snapshots (then timestamp required) ?? Provide detailed user story !

### devtime checks :
As a developer / resp. deployer,
* I want to be notified when a deliverable(s) has not changed while its service (definition) has changed in design / resp. impl, so I can look into development (?) / resp. deployment mistakes
   * => devtime (maven pom) / resp. runtime (classpath, osgi, maven deployment plugin) deliverable discovery

### runtime deliverable discovery :
As a deployer,
* I want to compare runtime discovered-deliverables (& conf ?) (using classpath or osgi) to implementation-discovered ones (project pom), so I can be sure that everything (deliverables & conf) has been deployed / is up to date
   * => runtime vs devtime deliverable comparison
   * => the best deployment or runtime deliverable discovery alternative out of : classpath, (osgi), maven deployment plugin


## CXXXXX (or others ?) - SOA Design doc

Informal design doc :
* As a business analyst / end user collaborating on design, I want to see and contribute on all of informal design SOA doc (& its changes...), be it on processes or interfaces (user or technical i.e. services), using text processor / spreadsheets / slides / images, so I can provide the business point of view
* As a developer collaborating on design, I want a wiki and HTML edition, so I can easily contribute service definition documentation

As a process analyst collaborating on design, I want to easily provide formal process definitions from their design tools

As a developer collaborating on design,
* I want support of main service types (SOAP and possibly JAXWS, REST / JAXRS, any HTTP REST), so I can use EasySOA in common SOA use cases
* I want to easily provide EasySOA with main service types' interfaces (SOAP and possibly JAXWS, REST / JAXRS, possibly SPoRE on client side), so I can define and maintain them
   * => upload, from source code URL (HTTP or SCM) (or generation to source code) ?

**Design doc :**
* business view (doc structure),
* business requirements (informal doc),
* formal expectations / rules (autodoc)


## CXXXXX (or others ?) - SOA Development doc
As a developer of a service consumer,
* I want to have documentation about how to depend from a deliverable (maven : artifact, repo) in my project
* I want to have documentation about how to deploy a deliverable (maven) set on my development platform
* I want to see all development SOA doc, be it manually entered or generated from (Java, WSDL) code

As a developer of a service implementation,
* I want to easily contribute manual documentation about those 3 on SOA deliverables (ex. on a deliverable about its services implementations, but also on group / package)

As a Java developer of a service consumer,
* I want to be able to tag a System as being a "proxy" / "connector" and by its technology (ex. Java), so that when I ask about a way to use (consume) in Java) a service consumed by such a "proxy" System, EasySOA will answer with this System

**Implementation doc :**
* autodoc (wsdl/javadoc à la apidocserver),
* manual (doc about tech archi, algos, entry points à la github's Readme ; maybe also bigger granularity doc : packages / groups),
* deliverable info (how to access it / refer to it : maven repository...)


## CXXXXX (or others ?) - SOA Deployment doc
As a developer / operator in deployment phase, I want to see all deployment / operation SOA doc

**Deployment doc :**
* how to deploy
* deployment parameters
* URL
* SLM
* ? SLA (endpoint can be modeled before it exists, see smarttravel / monitoring)

Further, doc branches out at all 3 levels to :
* Service Use Portal
* Expectations validation / sanity check dashboard / report


## CXXXXX - existing service refactoring
As a developer refactoring existing service implementations and exchanges,
* I want to listen, record and replay existing HTTP service calls, so that I can design comprehensive functional tests and easily get drivers for them
* I want to easily get simulations of those HTTP services providing the same behaviour, so that I can work without the actual service implementation
* I want to try slightly different versions of those service calls and simulations (request template suggestions), so that I can try easily try other tests & mockup implementations


## CXXXXX - mocking unimplemented services
As a developer testing code consuming an unimplemented service,
* I want to use FraSCAti Studio to mock it
* I want to use Talend Studio to mock it


## Improve - SOA testing levels
* As a service application (unit) tester, I want to mock all consumed services so that some behaviours will work while developing (running development instances, using service testing clients...) (using code mocks)
* As a service application tester, I want to mock all consumed services, make automated calls (drive) to the provided ones and check assertions on the resulting responses and / or state (using HTTP mocks), so that I can have (automated) check of some expected behaviours
* As an SOA integration tester, I want to proxy all service exchanges, do the same automated calls and assertion checks so that I can have (automated) check that the full SOA has the same behaviour has the application test


## design : workflow
As a business analyst in a Design context,
* I want to first model this context's business processes without any concern for technology, so that I can express eclusively and exactly its business aspects & end users' concerns

As a business architect (or platform operator ??) in a Design context,
* I want to then refine and specify how this context's business process are related to the business architecture (services consumed & exposed, but also which platforms will be responsible for implementing & deploying the (sub)workflow(parts)), so that consistence can be checked of the business architecture (everything necessary has been specified) but also later of the deliverables (indexed deliverable repository with parsed configurations ex. workflows) or / and deployed architecture (discovery, monitoring)
