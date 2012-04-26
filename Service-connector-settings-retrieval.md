This page is about technical solutions to retrieve connector settings from EasySOA Core and use it in technical workflow editors. The goals, extracted from [[EasySOA and workflow build process]], are the following:

* On modified editors, it shall be possible to retrieve service information based on the service name: endpoint URL, port name, operations, ...
* One shall be able to use the retrieved information to automatically fill service connectors settings.

## Solution #1: wizard
When adding an "application" (JWT) or a "connector" (Bonita Studio, others?), a wizard pops up, asking the user to provide information about the wanted service (say, a part of its name). A query is sent to EasySOA Core, and the result is displayed in a list. The user chooses one of the results, validates, then chooses an operation and its parameters. The application/connector is configured.

This solution is highly dependent on the editor. In Bonita, for example, parameters must be provided when configuring the connector, while in JWT they are linked to the application with arrows on the diagram. In fact, the only "generic" piece of software would be the code to query EasySOA Core and get the result.
