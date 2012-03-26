> This page is related to a feature currently in development ([Issue #106](https://github.com/easysoa/EasySOA/issues/106))

## Recording discovery exchanges

* See [[Exchange record, replay & more]]

## Creating a new scheduled validation

TODO

```xml
  <extension target="org.easysoa.core.service.ValidationSchedulerComponent" point="schedules">
    <!-- For Cron examples, see: http://www.quartz-scheduler.org/docs/tutorials/crontrigger.html -->
    <schedule runName="myRun" targetEnvironment="Master" cronExpression="0 * * * * ?" />
  </extension>
```

## Validation reports

TODO

<img src="https://github.com/easysoa/EasySOA/wiki/img/validation/scheduledValidation.png" />


