# Core model specifications (Work in progress)

    <<< Back to [[Final soa model design]]

_**!! CURRENTLY WORKED ON BY @mkalam-alami**_

## Introduction

This model has been initiated during the April, 11 "codecamp" attended by Open Wide, Nuxeo & EasiFab. Note that:

* The **vocabulary** has yet to be refined (e.g. some words weren't translated from French to English)
* The model is still **incomplete** and **subject to changes**, as it has to be tested against more use cases (including those from partners absent from the meeting)

## Summary 

1. [Concepts](#wiki-concepts)
2. [Global schema](#wiki-schema)
3. [Implementation constraints](#wiki-constraints)
  * [Versioning](#wiki-versioning)
  * [Roles and rights](#wiki-rights)
4. [Views](#wiki-views)

**Resources**

  * [Schema produced during the April, 12 codecamp](https://github.com/easysoa/EasySOA/wiki/img/model/codeCampScreen.jpg)

## <a name="concepts" />1. Concepts

The model is designed around three main categories of information:

* Design
* Implementation
* Deployment

Each facet of the SOA matches different concepts that are, however, linked together.

### Design-time concepts

* **Project**:
* **Requirements** (FR=Exigences):
* **System**:
* **Service**:
* **Provider**:
* **SLR**:

> TODO Schema

#### Comments
##### System
* We might want to rename this to "target", or "target system", or "system definition", or "system description". The word "system" alone is most generic and might prove confusing in the future.
In particular, it does not at all suggest that the system is hypothetical, that it is a system "to be" or "that was planned", much closer to a set of requirements than to a representation of the system, which can have multiple instances, _all of them_ satisfying the requirements.

##### Service
* Same remarks as above. "Service definition" or "service description" might be a wiser choice.
* _Note:_ If we used this word in its broadest meaning, a "Service" could be a desktop/web Application, a Web Service, or even an executable workflow.

##### Requirements
* These could be considered as a simple set of "attachments" to a "service". Indeed, the "service" object (in the "design-time concepts") is a representation of "something that we want to create". Therefore, requirements fit perfectly among the "attributes" of this object.
* The same reasoning could be used about "System".

##### Provider
* As we mentionned during the 2012/04/11 meeting, there will probably be two types of "providers": internal (refering to a "Service" object) and external (refering to an outsourced operation). In any case, before identifying the provider (mapping it to a service, or deciding it has to be outsourced), a set of requirements must be agreed on, and should be stored in this object: for instance "this provides information on the current weather, and takes a location as an argument". Therefore we should provide a requirement attribute for Provider as well.
* From an history point of view, it might be useful to be able to re-use a provider description in another system, for example by copying it and keeping a link to the "source" description. There is probably sometimes frequently used providers, even external ones, and in such case it might prove useful to be able to find what actual provider (which service from which company) was previously used.

### Implementation-time concepts

* **Deliverable** (FR=Livrable):
  * Deployable artifact location
  * Source code location
  * Datasets / Tests
  * Technical requirements 
  * Developer documentation
  * User documentation
  * Deployment recipes

> TODO Schema

### Deployment-time concepts

* **Environment**:
* **DeployedDeliverable** (FR=Implantation):
* **Environment**:
* **Environment**:

> TODO Schema

## Transversal concepts

* **Project**:

> TODO Schema?

## <a name="schema" /> 2. Globlal schema

> TODO Schema

## <a name="constraints" /> 3. Implementation constraints

### <a name="versioning" /> Versioning

### <a name="rights" /> Roles and rights

## <a name="views" />4. Views
### Dependency hierarchy
This would be a view in which the root is the system, its children are end-user services, grand-children are the services providers, their own children are (optional) providers' internal implementations as services, whose children are their own providers, and so on.

    MySystem
    |_ MyService1
    |  |_ Provider1.1
    |  |  |_ MappedService1.1
    |  |     |_ MappedService1.1's provider 1
    |  |     |_ MappedService1.1's provider 2
    |  |_ Provider1.2 (outsourced)
    |_ MyService2
       |_ Provider2.1 (outsourced)
       |_ Provider2.2
          |_ MappedService2.2
             |_ MappedService2.2's provider 1
             |_ MappedService2.2's provider 2

This would, in particular, allow to transparently get a hierarchised view like "system > workflow > service", since workflows will probably be services that are only used by end-users

An important question here is: where should we stop ?

* At an arbitrary depth
* Never, but the user has to unfold a node to dynamically retrieve its children
