# Core model Types & Properties

    <<< Back to [[Final soa model design]]

Below is a list of all model entities and their related properties/relations with other entities [WORK IN PROGRESS]

## Design

* **Requirements** 
  * "Task" name
  * Business design requirements
  * Technical architecture requirements
  * *Systems and Services impacted by the requirements*
* **Service**
  * Name
  * *Service Provider*
  * *SLR documentation*
  * *Deliverables that implement it*
  * *Endpoints that make it available*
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
  * File name / ID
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
  * *Related Endpoints*
* **Endpoint**
  * *Source DeployedDeliverable* (Default: "Unknown Deliverable")
  * *Provided Service*
* **SLA**
  * *Related Endpoint*
  * SLA documentation
* **SLM**
  * (Monitoring data)