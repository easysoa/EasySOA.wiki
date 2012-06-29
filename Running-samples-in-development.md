## Running PureAirFlowers (PAF)
* server

Enter in easy-soa-paf-samples maven project
Then in the package org.easysoa.samples.paf run or debug as junit Test the PureAirlowerServer class.

## Running SmartTravel (Galaxy demo)

* mocks

Enter in easysoa-sample-smarttravel-services-backup maven project
Then in the package net.server run or debug as junit Test the Server class.

* starter

Enter in easysoa-sample-smarttravel-trip maven project

Inside the test's sources in package com.openwide.easysoa.galaxydemotest GalaxyDemoTestStarter debug as junit test GalaxyDemoTestStarter

## Running Samples Event glue Test

#### Prerequisites 

This test should be launched after launching  The PureAirFlowers Server and the Smart Travel

Enter in easysoa samples project folder then in easy-soasample-events, run the EventPafSampleGlueStarter test class.

The test will process like the schema:

![d](sample-events.png)