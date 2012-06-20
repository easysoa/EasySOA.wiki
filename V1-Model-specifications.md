    <<< Back to [[EasySOA 1.0 specs]]

## Summary

1. [Design](#wiki-1)
2. [Implementation](#wiki-2)
3. [Deployment](#wiki-3)
4. [Transversal](#wiki-4)

<img src="img/v1/model-small.png" />


### <a name="1" />Design

### Service / Software

The word *Service* stands for a definition of a web service, independently from its implementation or the endpoint where it will be deployed.

The word *Software* stands for a software component (or brick application) whose supporting technology may not have been determined, but is known to be homogeneous. For example, a *Software* in EasySOA may not be implemented using both PHP and Java code. If it is, then the *Software* should be modeled as a *System* which contains two software components.

The main difference between *Services* and *Software* is that software components cannot provide any web service. They are used to represent, for example, "connectors" for developers, i.e. sources to ease the use of a web service ; they are also ideal to store Workflows or even UIs that require web services.

The *Service* represents the design-level information of the web services: its primary purposes are to collaborate during the design phase, hold arbitrary functional documentation, and maintain a relation between all implementations of the same service. The core model is unable to store dependency requirements between services (e.g.: BPMN documents can be imported as part of the documentation, but it's information cannot be parsed and maintained within the model) ; this feature is added by further extensions to the model.

### <a name="2" />Implementation

### Deliverable / ServiceImplementation

One *Deliverable* matches one artifact, that can potentially be deployed by EasySOA (if the technology is supported), and can contain or not *ServiceImplementations*.

*Deliverables* that do not either implement or require web services don't really have a use as part of the model, and should not be stored. In order to be able to deploy those too, we'll use the specificities of each supported technology during deployment: e.g. Maven POMs will be parsed when we want to deploy the dependencies, instead of storing these dependencies within the model.

While it is not an encouraged practice, *Deliverables* can contain hard-coded dependencies to *Endpoints*.


### <a name="3" />Deployment

### Environment / DeployedDeliverable

*DeployedDeliverable* = 1 *Deliverable* deployed on 1 *Environment*. Each *DeployedDeliverable* can expose zero (if it is a *Sofware*), or one or more *Services*, each one being made available on one *Endpoint*.

When *Deployables* are managed by EasySOA (i.e. handles deployment/start/stop/etc.), *DeployedDeliverables* allow to track the state of these *Deployables* (see *DeployedDeliverables.State*).

### Endpoint

An *Endpoint* can depend on other *Endpoints*: this relation serves as the storage of service dependencies. Not only the services dependencies are useful information as such, but also it might serve for the generation of [[URLs configurations|User-story-:-Configuration-and-deployment]] (URL lists as a .properties file for instance).

**NOTE:** To make things clear, there are two things that need to be explained:

1. The core of the model aims at storing what is expected for the SOA. The main consequence of this is that *Endpoints* that are created do not necessarily exist nor match the expected service. The import of a SCA component, for instance, will generate several *Endpoints* and create relations between them without asking questions. Comparing what is expected to what is actually exposed is the role of the *Validators*.

2. It is irrelevant here to store dependencies between *Services* (= service definitions). While these relations are conceptually interesting, in practice there are only two ways to make a service depend clearly on another:

* Either by hard-coding this dependency in the *Deliverable*
* Or by making it part of *DeployedDeliverable* deployment parameters

This is represented in the model by the fact that both classes extend *EndpointConsumer*. In either way, it results in having *Endpoints* depending on other *Endpoints*. This might sound like a limitation, but this approach has several advantages:

* It is simple
* Several implementations of a *Service* might have different dependencies anyway
* It does not refrain from implementing any EasySOA feature. For example, if we want to develop a new implementation of an existing service, we can still ask provide forking:
  * First, the user has to choose a specific *DeployedDeliverable* to fork (e.g. "Deployable that implements Service A from production"), making it enough information for EasySOA to retrieve which *Endpoints* will be published and their dependencies.
  * Once the service is forked, one or more *Endpoints* are created, that inherits the dependencies from production. The user can then change these dependencies to make them fit a development environment, for instance by replacing each required service with a mock. EasySOA can assist this step by suggesting, for each dependency, *Endpoints* that match the same *Services*.
* Regarding the ability to store dependencies specified during design time (and to use these data for validation), see *ArchitectureRequirementsDocument + ArchitectureRequirementsValidator*.


### <a name="4" />Transversal


### Document

A *Document* stores information related to one or more system(s)/service(s)/etc. A specific class is defined for documents because:
* Each one of them should be independently linked to the anything that relate to it. For instance, a document might affect several *Services*, or a whole *Deployable* ; or several documents can be attached, project after project, on the same *Service*.
* *Documents* can be either business-oriented or technical, thus can be relevant to different user roles. The target roles should be defined during document creation, allowing to display the document differently (or even hide it) according to the user.

### System / Managed System

*Systems* are usually an arbitrary set of *Services* that are relevant to certain user roles. But more exactly, Systems can store anything such as *Services, Deployables* or even other *Systems*, making them similar to the notion of folders. Thanks to this generic definition, any user can build a system that makes sense to him (an application, an API, etc.). These could even be generated, like media players' automatic playlists (thus the *ManagedSystems*).

*Systems* serve as the basis for the creation of various document hierarchies, as needed to explore the repository. They can also be attached documentation that will then be attached to all children.

**Example: "Requirements system"** = Set of documents that describe the design of a set of additions/changes to the SOA. Serves as a space of storage for *RequirementsDocuments* (both business design and application architecture), and as a collaborative space to work on design-related topics.

### SOANode

All types of *SOANodes* (Service, Software, Deliverable, ServiceImplementation, DeployedDeliverable, Endpoint, System) have in common:

* An ID
* A name
* The ability to have *RequirementsDocuments* attached
* The ability to have any additional documentation attached
* The ability to collaborate on them
* Except System, they have a lifecycle state: Placeholder, Project, Validated

NOTE: The "placeholder" state stands for any node that has been EasySOA created by anticipation, but do not exist yet at that time. For example, using a BPMN file to build the SOA structure will create placeholder *Endpoints* (among others) for the "production" environment.

