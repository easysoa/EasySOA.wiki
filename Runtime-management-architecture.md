> For how to use the current implementation of this feature, see [[Runtime management]].

## Summary

* <a href="#wiki-n">Initial needs</a>
   * <a href="#wiki-nf">Functionality</a>
   * <a href="#wiki-nc">Core technologies to support</a>
* <a href="#wiki-s">Current architecture</a>
   * <a href="#wiki-sa">Abstract model</a>
   * <a href="#wiki-sc">Core supported technologies</a>
   * <a href="#wiki-si">Interfaces</a>
   * <a href="#wiki-se">Addendum: List of possible implementations</a>

## <a name="n" />Initial needs

### <a name="nf" />Functionality

EasySOA needs to allow for the deployment and startup of web services on various application servers, in order to:

* Allow to use FraSCAti Studio as an EasySOA Light runtime, and as the proxy provider for EasySOA ;
* Ease the deployment of web services for application servers, mainly simple, configuration-based systems (such as SoapUI, Bonita...).

It has to allow for users to easily deploy one or several artifacts to the corresponding server, then have start/stop control over the server in question. An additional requirement is to be able to get information about each deployables' dependencies, or even, if possible/relevant, automatically deploy and launch said dependencies on user request.

While we do not have the ambition to support major all major service stacks, the solution aims to be easily extensible by making the architecture pluggable.

### <a name="nc" />Core technologies to support

* **Maven**: Maven repositories are a major source of deployable artifacts ; supporting Maven would allow to deploy such artifacts on any compatible application server. A second aspect to handle is the support of POM artifacts as a source of information to retrieve dependencies.
* **FraSCAti/FraSCAti Studio**: As a part of EasySOA itself, FraSCAti represents a first, major use case for artifact/runtime management, and as such must be a first-class supported stack.
* **EasySOA Core Model**: By interacting with the EasySOA model, we should be able to retrieve information about deployables (e.g.: thanks to [discovery by classpath analysis](Discovery-by-classpath-analysis)) and service dependencies, which should additionally allow for a tighter integration with the rest of EasySOA.
* **EasySOA Artifact Repository**: While it is not specified yet, it is planned to provide a form of technology-agnostic deployable repository within EasySOA (Nuxeo?), in order to make it easier to support non-Maven compatible servers(*)

(*) Some additional servers we could support are **SoapUI** and BPM engines (**Bonita**), whose "deployables" are simply configuration files that could easily be stored as documents within the service registry.

## <a name="s" />Current architecture

The implementation of the runtime management is done with the [easysoa-registry-runtime-management](https://github.com/easysoa/EasySOA/tree/master/easysoa-registry/easysoa-registry-runtime-management) project.

### <a name="sa" />Abstract model

The abstract model revolves around the abstract notion of **Deployable**, meaning a file or set of files that can be deployed and run on an application server. Other entities are:

* **Deployable provider**: Software capable of storing and providing deployables ;
* **Deployable descriptor provider**: File or software providing **Deployable descriptors**, meaning information regarding a deployable and/or its dependencies, at least allowing to retrieve the matching deployable within the Deployable provider ;
* **Runtime server**: Where deployables are deployed and launched.

Each entity matches one or several interfaces that one needs to implement in order to make it supported by EasySOA.

### <a name="sc" />Core supported technologies

Here is how some of the technologies we could support match the different concepts:

<table>
<tr>
  <th></th>
  <th>Maven techs</th>
  <th>FraSCAti techs</th>
  <th>EasySOA techs</th>
  <th>SoapUI techs</th>
  <th>Generic</th>
</tr>
<tr>
  <td>Deployable</td>
  <td>Maven artifact</td>
  <td>FraSCAti Studio<br/>template (<u>TODO</u>)</td>
  <td></td>
  <td>SoapUI configuration (<u>TODO</u>)</td>
  <td></td>
</tr>
<tr>
  <td>Deployable Descriptor Provider</td>
  <td>Maven repository: POMs</td>
  <td></td>
  <td>EasySOA Core Model (<u>TODO</u>)</td>
  <td></td>
  <td></td>
</tr>
<tr>
  <td>Deployable Provider</td>
  <td>Maven repository: JARs</td>
  <td><i>(FraSCAti Studio<br/>tpl. repository?)</i> (<u>TODO</u>)</td>
  <td>EasySOA Repository (<u>TODO</u>)</td>
  <td></td>
  <td></td>
</tr>
<tr>
  <td>Deployable Server</td>
  <td></td>
  <td>FraSCAti [Studio] (<u>TODO</u>)</td>
  <td><i>(Node Light server?)</i> (<u>TODO</u>)</td>
  <td>SoapUI mocks server (<u>TODO</u>)</td>
  <td>Copy/paste<br/>server</td>
</tr>
</table>

### <a name="si" />Interfaces

Here is the list of the main interfaces of the abstract model:

**DeployableDescriptor**
Provides information about a deployable

> Object getId() // Any ID or hash defining the deployable in a unique way    
> List<DeployableDescriptor> getDependencies()   
> boolean areAllDependenciesKnown() // (*)

**DeployableDescriptorProvider**
Source of information regarding deployables.

> DeployableDescriptor fetchDeployableDescriptor(Object id)

**Deployable extends DeployableDescriptor**
Describes a deployable (can be a file or a directory).

> InputStream getInputStream()
> String getName()

**DeployableProvider**
Allows to retrieve deployables

> Deployable fetchDeployable(Object id) // (\*\*)

**DeployableServer**
The entry point for EasySOA to control servers. All functionality is contained within embedded services that can be or not supported according to the server type.

> String getName()
> DeploymentService getDeploymentService()    
> ServerControlService getServerControlService()   
> EventListenerService getEventListenerService()

**DeploymentService**
Allows to send or remove deployables

> boolean deploy(Deployable d) // (\*\*) (\*\*\*)   
> boolean remove(Deployable d) // (\*\*) (\*\*\*)

**RuntimeDeployableService**
Allows to start/stop the server

> boolean deploy(Deployable d)   
> boolean undeploy(Deployable d)
> boolean start(Deployable d)   
> boolean stop(Deployable d)
> List<Deployable> getDeployedDeployables()

**RuntimeEventService**
Empty interface, allows to handle various server events. Example implementation:

> boolean addOnDeployListener(OnDeployListener listener)    
> boolean addOnStartUpListener(OnStartUpListener listener)

* (\*) Returns true if we are sure no dependency is missing. Might be false if the Descriptor comes from some incomplete information from the EasySOA model.
* (\*\*) At this point, the implementing class should test the given parameter to make sure the deployable/deployable descriptor is indeed supported.
* (\*\*\*) The server should, according to its configuration, decide whether to restart at this point the whole server, immediately start the specified deployable (FraSCAti/FraSCAti Studio), etc.

### DeployableController

EasySOA uses what is called **DeployableControllers** to handle the management of deployables. Aimed to be configured by users through the UI, it allows to:

* Specify one (TODO: or more) DeployableProviders ;
* Specify one server ;
* Specify a list of deployables to manage (through their deplyable ID) ;
* ...Then allow to easily control the deployment from the provider(s) to the server.

While DeployableControllers can be used programmatically, they are primarily used within EasySOA, combined with extension points to provide an easy way to define servers & providers that can be used through the EasySOA UI. For more information, see [[Runtime management]].

### <a name="se" />Addendum: List of possible implementations

* **Deployable**
  * MavenArtifact
  * FraSCAtiStudioTemplate
  * SoapUIConfiguration
  * BonitaWorkflow
* **DeployableDescriptorProvider**
  * MavenPOM `(provides one MavenArtifactDescriptor)`
  * MavenApplicationPOM `(provides all MavenArtifactDescriptors from all child modules)`
  * EasySOAModelAPI `(allows to retrieve various types of DeployableDescriptors)`
* **DeployableProvider**
  * MavenRepository `(retrieves MavenArtifacts)`
  * FraSCAtiStudioTemplateRespository `(retrieves FraSCAtiStudioTemplates)`
  * EasySOARepository `(retrieves SoapUIConfigurations & BonitaWorkflows)`
* **DeployableServer**
  * AbstractFraSCAtiServer
     * LocalFraSCAtiServer
     * RemoteFraSCAtiServer
  * SoapUIServer `(always local)`
  * AbstractBonitaServer
     * LocalBonitaServer
     * RemoteBonitaServer
  * AbstractCopyPasteServer `(with some configuration, is enough to support deployment to Tomcat for instance)`

