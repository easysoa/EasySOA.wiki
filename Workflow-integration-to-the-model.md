**CAUTION: THIS IS OUTDATED!** An update should come when the core model will be finalized.

This page shows how the workflow data map to the general [EasySOA Core model](Final-soa-model-design).

Note: before even starting to talk about integration, it would be wise to define the point of the BPM aspect in EasySOA. This definition can be found on page [[EasySOA and workflow build process]] (this pages also provides some hints about the vocabulary).

# Mapping
As a reminder, [here](img/model/finalModel.png) is the current version of the EasySOA Core model.

* **Workflow**: _ServiceClient_. A workflow can be seen as an "application" that "requires" services, since some of its activities consist in calling services.
* **Business workflow diagram**: _RequirementsDocument_.
* **Technical workflow diagram**: _RequirementsDocument_.
* **Executable workflow**: _Deliverable_.
* **Sub-workflow**: the link between a workflow and the sub-workflows it calls can be represented by _references_ from _RequirementsDocument_. That means we only represent links between diagrams (to ease navigation), since workflows are not central to our model: _services_ are.
* **Activities**, **Actors**, **Lanes**, etc. (workflow diagram items): not modeled. Details about a workflow are available in a workflow diagram, and users should refer to it, would they need to.
* **Connectors**: only partially modeled. As EasySOA is mainly about SOA, we focus on _services_ used in workflows (potentially by the means of connectors). This is represented by the link _requires_ from ServiceConsumer (the workflow) to ServiceReference (the service).
