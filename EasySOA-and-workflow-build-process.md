Here is a rough description of the workflow "build process" as we see it. We chose the perspective of information flow, as EasySOA's main functionality is about documenting.
The notation is loosely based on UML. Here is the meaning of each construct:

* Actors are human users
* Components are pieces of software performing automated tasks and interacting with users
* Arrows represent flow of information between these components and actors

As for the vocabulary, here are some quick definitions:

* **_Business_ workflows** are "raw" business process models, carrying no technical information. **Example:** [BPMN2](http://en.wikipedia.org/wiki/Business_Process_Model_and_Notation) files without engine-specific data.
* **_Technical_ workflows** are refined business process models, with technical information (connectors settings, services endpoints). **Example:** ".workflow" files in [Eclipse JWT](http://www.eclipse.org/jwt/) or [BPMN2](http://en.wikipedia.org/wiki/Business_Process_Model_and_Notation) files with engine-specific connector settings. 
* **_Executable_ workflows** are deployable files that provide process definitions to workflows engines. They include a good deal of engine-specific data. **Example:** Bonita ".bar" files.

[[img/model/bpm/informationflow_no_repository.png]]

We can see a few problems here:

* **Users have no centralized place for written communication about workflows.** Classical solutions for commenting (like adding ".doc" files along with the models) bring up new issues when using them collaboratively.
* **Versioning has to be managed manually by architects.** SCM systems are overkill for these files (which are mostly either binary or XML-based), and are mostly aimed at technical users. 
* **Files are exported/imported manually.** Coupled with versioning problems, this may add a great deal of complexity to the process. 
* **Services information is provided manually by the technical architect.** This involves many painstaking copy/paste, and any typo can make the description completely unusable, involving potential runtime errors.

In other words, actors spend some time working on data just to organize it, with mixed results. This is simply a waste of time, since automated tools could do most of the job. 

# First solution: light integration

This solution involves only little changes to editors with few chances of unfeasibility. On the other hand, it does not provide a full integration with EasySOA.

[[img/model/bpm/informationflow_easysoa_autorelease.png]]

Here, the process is improved in several ways:

* Versioning is made easier thanks to the Nuxeo platform. Whenever a file is ready for release, it is transfered to EasySOA (directly from the editor, or -- if not compatible -- manually using a web import form) and is stored along with older versions. 
* EasySOA helps in documenting workflows. Files can be commented, organized. (See [[Final soa model design]] for more information)
* Workflow editors can capitalize on EasySOA's services repository to fill services information automatically. Technical architects only have to choose which service in the current IS they want to use.

Non-trivial features could capitalize on these added information in EasySOA (Using workflow definitions, or data provided by editors when exporting). Here are some: 

* **Automatic business process hierarchy extraction.** Links between processes and sub-processes could be modeled in EasySOA.
* **Automatic service dependency extraction.** Links between processes and services they use could be modeled as well.

Still, another problem persists: import (and potentially export) are manual. This stems from the editors, which typically use local storage to access (read, write) their files.
We could go a step beyond and use EasySOA as a storage provider.

# Second solution: heavy integration

[[img/model/bpm/informationflow_easysoa_import_export.png]]

As we can see, EasySOA becomes the central hub of business process information.
At all times, the information about the business/technical workflows is accessible (and up-to-date) in EasySOA, which then provides a full-featured online storage facility.

There are some drawbacks to this solution, though.

* **Editors modification** In order to provide seamless integration with EasySOA, editors have to be modified. This means that:
  * Not every editors can be integrated, for multiple reasons (license, lack of plugin system, cost, ...).
  * Therefore, manual import/export features must be provided alongside heavily integrated features.
* **Network dependency** Since EasySOA is probably not running on the same machine as the editor, you must be connected to the same network in order to save a workflow-related file. Thus:
  * This kind of architecture prevents offline editing of diagrams, since nobody wants to work on something they are not sure they are going to be able to save. 
  * Even if the online storage feature is kept compatible with offline storage, the resulting system would lose its consistency: it would not promote online storage, resulting in some files beeing stored locally, some others online...
* **ROI** The added ease of use (no need to take care of local files) might not be enough to justify such works. A careful study on several editors has to be carried out before starting to work.

Such a solution would make much more sense if implemented in a radical way, but in this case it would probably become somewhat impractical.