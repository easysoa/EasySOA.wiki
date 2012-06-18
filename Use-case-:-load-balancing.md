    <<< Back to [[Final soa model design]]

## Description

A company exposes an **Endpoint** for a web service, which is meant to be consumed by several **Organizations**. This endpoint is only a front-end that acts as a load balancer for multiple **Endpoints** that expose the same underlying web service.

Goals:

* Make EasySOA check the URLs configuration for the front-end, to ensure that all URLs lead to the same webservice, only on different endpoints?
* Be able to view the list of all endpoints hidden behind the load-balancer
* Monitor these endpoints to check their availabilty
* Assuming EasySOA is in charge of the deployment of all services, 

## Requirements


