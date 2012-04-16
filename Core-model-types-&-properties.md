# Core model Types & Properties

    <<< Back to [[Final soa model design]]

Below is a list of all model entities and their related properties/relations with other entities

## Design

* **Requirements** 
  * "Sub-project" name
  * Business design requirements `(Deserves a specific doctype?)`
  * Technical architecture requirements `(Deserves a specific doctype?)`
  * *Systems and Services impacted by the requirements*
* **Service**
  * ID (voir Endpoint)
  * Name
  * *Service Provider*
  * *SLR*
  * *Deliverables that implement it*
  * *Endpoints that make it available*
  * Required Services (?)
  * Additional documentation
* **System**
  * Name
  * *Related business design requirements*
  * *Related technical architecture requirements*
  * *Related services*
  * *User roles to which the system is of interest*
* **Provider**
  * Name
  * Whether the provider is external (not managed by the EasySOA instance)
  * *(Provided Service(s)?)*
* **SLR**
  * Requirements documentation
  * *Related Service*
  * *Related Provider*

## Implementation

* **Deliverable**
  * Name
  * *Implemented Services*
  * *Deployed instances (DeployedDeliverables)*
  * ID / File name
  * Deployable artifact location
  * Source code location
  * Datasets / Tests
  * Technical requirements 
  * Developer documentation
  * Deployment recipes

## Deployment

* **Environment**
  * Name
  * Type (Staging/Personal/...)
  * *Related DeployedDeliverables*
* **DeployedDeliverable**
  * *Related Deliverable*
  * *Related Endpoints*
  * Technology-specific deployment parameters
* **Endpoint**
  * *Source DeployedDeliverable* (Default: "Unknown Deliverable")
  * *Provided Service*
  * URL
  * EasySOA Proxy URL (Format; .../*Environment*-name/*Service*-ID?)
  * SLA documentation
  * Service-Level Monitoring data