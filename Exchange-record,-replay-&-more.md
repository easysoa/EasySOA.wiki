## Summary

1. [Recording exchanges](wiki-1)
  1. [Prerequisites](wiki-11)
  2. [Run manager UI](wiki-12)
  3. [How to make exchanges to record](wiki-13)
2. [Replay & validation using the service registry](wiki-2)

## <a name="1" />Recording exchanges

### <a name="11" />Prerequisites

* Either run the v0.4 demo or later
* Or build and run manually the service registry (see [[Setting up the service registry]]) + the node server (see [[Setting up the discovery by browsing tool]])

### <a name="12" />Run manager UI

Just browse to [[http://localhost:8084]] to access the "run manager" UI. From there, you can create and delete "runs" which are simply a ordered set of HTTP requests, recorded on demand.

Usually, the process would be:

1. Type the name of a new run, and start it
2. Make some exchanges to let them be recorded
3. Stop the run (it will be saved automatically)

[[/img/proxy/runManager.jpg|height=300px]]

### <a name="13" />How to make exchanges to record

When a run is recording, exchanges are captured from two sources:

* From every application configured to use the HTTP monitoring proxy (example: *Pure Air Flowers* sample)
* From Nuxeo, thanks to a servlet filter (all HTTP requests are captured)

In order to make a feature such as the [[scheduled validation|Scheduled validation & report]], a useful set of exchanges to record would be the REST requests that led to the discovery of services. In order to do that, simply use, for instance, the [[Discovery by Browsing]] to find some services.

## <a name="2" />Replay & validation using the service registry

Once you have recorded a run, it is possible to use it to trigger a run-based validation. 

1. Open the service registry
2. Browse to the EasySOA tab (on the top menu), and choose "Validation"
3. Confirm to run the validation and make the report appear.

[[/img/validation/validationForm.jpg]]