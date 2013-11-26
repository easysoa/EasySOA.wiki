[[/logo.png|height=75px]]

**EasySOA Registry is an open, agile and non-instrusive governance solution for service-oriented Information Systems**.

**EasySOA Light** helps testing new things out, and **EasySOA Integration** makes it all fit in your Information System. Together, they  build on the web and Open Source technologies to make Service Oriented Architectures (SOA) simpler to use.

* [Download](http://www.easysoa.org/welcome/download/)
* [Website](http://www.easysoa.org/)
* [Support](http://technologies.openwide.fr/Solutions/Easy-SOA)
* Documentation below


## Use EasySOA

### EasySOA Distribution

<table>
<tr>
<td><b>[[Using EasySOA v2.0|EasySOA v2.0 Doc]]</b></td>
<td>[[Using EasySOA v1.0|EasySOA v1.0 Doc]]</td>
<td><b>[[Using demo v0.4|Demo v0.4 Doc]]</b></td>
<td>[[v0.3|Demo v0.3 Doc]]</td>
<td>[[v0.2|Demo v0.2 Doc]]</td>
<td>[[v0.1|Demo v0.1 Doc]]</td>
</tr>
</table>

### Using specific components

<table>
<tr>
<th>Service discovery</th>
<td><code>At design time</code><br />[[Importing an SCA model]] (in 0.4), [[Exporting from Eclipse JWT et al.]]</td>
<td><code>At development time</code><br />[[Parsing Java source code]], by using FraSCAti or Talend's Studios</td>
<td colspan="2"><code>At runtime</code><br />[[By Browsing|Discovery by Browsing]] ([[manual set up|Setting up the discovery by browsing tool]]), [[By Monitoring|Discovery by Monitoring]], [[At runtime startup|Discovery at runtime startup]] (in 0.4), [[By classpath analysis|Discovery by classpath analysis]](in 0.4), Using OW2 Jasmine probes</td>
</tr>
<tr>
<th>Service registry</th>
<td>[[Service indicators]]</td>
<td>[[Matching dashboard]]</td>
<td>[[Endpoint state indicators]]</td>
</tr>
<tr>
<th></th>
<td>[[Service browsing]]</td>
<td>[[SOAPUI Integration]]</td>
<td>[[Collaborative features]]</td>
</tr>
<tr>
<th></th>
<td>[[Overview|The Service Registry]] (OBSOLETE for 0.4)</td>
<td>[[Services monitoring dashboard]] (in 0.4)</td>
<td>[[Runtime management]] (in 0.4)</td>
</tr>
<tr>
<th></th>
<td>[[(for 0.4) Setting up the service registry outside of a release|Setting up the service registry]]</td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<th>Light service development</th>
<td>[[FraSCAti Studio]]</td>
<td>[[Service Scaffolder]]</td>
<td>[[Exchange record, replay & more]]</td>
</tr>
<tr>
<th>Sanitizing services</th>
<td>[[Publishing and forking environments]] (in 0.4)</td>
<td>[[SOA sanity check dashboard]] (in 0.4)</td>
<td>[[Scheduled validation & report]] (in 0.4)</td>
<td></td>
</tr>
<tr>
<th>Event subscription</th>
<td>[[Setting up the service event subscription UI]]</td>
<td>[[Using the service event subscription UI in production]]</td>
<td></td>
</tr>
<tr>
<th>Integration extensions</th>
<td>[[Business Process design and export to EasySOA using Eclipse JWT ECM export]]</td>
<td>[[SOA-consistent BPM solution with Scarbo 2]]</td>
<td>[[Business monitoring using EasiFab, OW2 Jasmine and Talend SAM]]</td>
</tr>
</table>

### Customizing EasySOA

<table>
<tr>
<th>Add new properties, document types or more</th>
<td>[[Configure using Nuxeo Studio]]<br/>(easy, online, visual way)</td>
<td>[[Making changes to the SOA model and API]]<br/>(developer way, with technical reference)</td>
</tr>
<tr>
<th>Get the data in & out of the registry</th>
<td>[[Accessing the SOA model remotely]]</td>
<td>[[Bulk export]]</td>
</tr>
<tr>
<th>Discovery proxy configuration</th>
<td>[[Discovery proxy configuration]]</td>
<td></td>
</tr>
</table>



## Learn its architecture

<table>
<tr>
<th>Global architecture</th>
<td colspan="3">[[Current global architecture]]</td>
</tr>
<tr>
<th>Service registry</th>
<td>[[Model overview]]</td>
<td>[[Discovery API]]</td>
<td>[[SCA Import]]</td>
</tr>
<tr>
<th></th>
<td>[[Runtime management|Runtime management architecture]]</td>
<td></td>
<td></td>
</tr>
<tr>
<th>Other components</th>
<td>[[EasySOA Light]]</td>
<td>[[Discovery by Monitoring architecture]]</td>
<td>[[Messaging API and templating engine]]</td>
</tr>
</table>



## Contribute

<table>
<tr>
<th>Getting started</th>
<td>[[Development Environment]]</td>
<td>[[Building EasySOA]]</td>
<td>[[Projects hierarchy]]</td>
<td>[[Coding conventions and licensing]]</td>
</tr>
<tr>
<th>Project tools</th>
<td>[[Github issues|https://github.com/easysoa/EasySOA/issues]]</td>
<td>[[Editing this wiki locally]]</td>
<td><i><acronym title="(only available to Open Wide for now)">Continuous Integration</acronym></i></td>
<td></td>
</tr>
<tr>
<th>Help</th>
<td>[[Git Quickstart]]</td>
<td></td>
<td></td>
<td></td>
</tr>
</table>



## Developer documentation

### General documentation

  * [[Releasing EasySOA]]
  * [[Used ports]]

### Service registry

  * [[Developing on the Service Registry]]
  * [[Using Nuxeo IDE]]
  * [[Making changes to the SOA model and API]]
  * [[Nuxeo CoreSession and Transactions]]
  * [[Service finder strategies reference]]
  * [[Nuxeo quick reference]]

### Other components

  * [[Running samples in development]]
  * [[Packaging Talend services samples]]
  * [[Create mock for WSDL web services]]
  * [[Service Exchange Event subscribers management]]
  * [[Frascati SCA Composite files]]

### Miscellaneous

  * [[Maven tips and good practices]] | [[Debugging node.js]] | [[Video recording process]] | [Markdown notes conversion](https://github.com/easysoa/EasySOA/tree/master/communication/markup)

## Specifications
  * **[[Final SOA model design]]**
  * **[[Final monitoring design]]**
  * **[[EasySOA 1.0 specs]]**

## Use Case
  * [[AXXX Use Case]] 

## EasySOA Integration Architecture
  * EasySOA Integration Architecture - Design Platform (see JWT below)
  * [[EasySOA Integration Architecture - Development Platform]] (FraSCAti Studio, Talend Studio)
  * [[EasySOA Integration Architecture - Monitoring Platform]] (JASMINE)

## General discussion
  * [[Global Issues]]
  * [[Nuxeo Architectural Issues]] | [[Nuxeo and SOAP]]
  * [[EasySOA Light Architectural Issues]]
  * [[Frascati in Nuxeo Architecture]] | [[FraSCAti Architectural Issues]] | [[Frascati in Nuxeo Alternatives]]
  * [[Monitoring authentication alternatives]]
  * [[List of prototyped features]]
  * [[EasySOA proxy use cases]]
  * [[Service use form mock]]
  * [[Code processors study|Code processors]]
  * [[Runtime management architecture]]
  * [[EasySOA and workflow build process]]
  * [[Embedded webapp access to EasySOA from Eclipse]]
  * [[Survey: Rapid Application Development]]
  * [[FraSCAti Studio feedback]]
  * [[Talend service activity monitoring]]
  * [[Frascati internal components migration (tinfi, juliac, fractal ...)]]
  * [[Resource Download Architecture]]
  * [[Long running tasks & workflows in Nuxeo]]
  * [[Resource Update Architecture]]
  * [[Migrating from 0.4 to EasySOA v1.0]]