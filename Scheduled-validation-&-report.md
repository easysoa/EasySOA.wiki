> This page is related to a feature currently in development ([Issue #106](https://github.com/easysoa/EasySOA/issues/106))

## Summary

1. [The process](#wiki-1)
2. [Creating a new scheduled validation](#wiki-2)
3. [Validation reports](#wiki-3)

## <a name="1" />The process

**Discovery recording**

* Use run manager to create and start a new record run (see [[Exchange record, replay & more]])
* Use any discovery tool to trigger dicovery notifications to record
* Stop the record

<img src="img/validation/schedVal.png" />

**Discovery scheduling/execution/validation**

* Configure replay scheduling though an XML contribution **(see <a href="#wiki-a">below</a>)**
* Run Nuxeo
* When the scheduled validation is run, a report is made and saved **(see <a href="#wiki-b">below</a>)**

<img src="img/validation/schedVal2.png" />

## <a name="2" />Creating a new scheduled validation

```xml
  <extension target="org.easysoa.core.service.ValidationSchedulerComponent" point="schedules">
    <schedule runName="myRun" targetEnvironment="Master" cronExpression="0 * * * * ?" />
  </extension>
```

## <a name="3" />Validation reports

Reports can be found stored as **files** attached to the Workspace document.

<img src="https://github.com/easysoa/EasySOA/wiki/img/validation/scheduledValidation.png" />


