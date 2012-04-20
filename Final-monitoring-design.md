## Monitoring architecture

The EsaySOA Monitoring  will process like this:

![zzzzz](img/architecture/monitoringachitecture.png)

The Proxy will handle all the calls and give them to the Handler Manager. This one will call all these Handle component which implements the same java interface named HandlerManager. It will be possible for the user to add his own component by adding it from java code or adding the component in the appropriate composite file.
The three handlers predefined are RecordHandler, EventHandler and MonitoringHandler.

### RecordHandler
 The work of this handler is exclusively to record the calls for replaying.

### EventHandler
This one is used for events counting. We will add other roles if necessary. But it is not defined yet.

### MonitoringHandler
This handler's role is to generate web services calls's informations(SOALatency responseTime...) for EasiFab. 

## Monitoring event model

### EasiFab / Jasmine needs
For their own treatments they need some informations which are: 

#####SOALatency
It's an integer. which is calculated by MonitoringHandler. it's the result of this calcul: t2-t1+t4-t3.
#####ResponseTime
It's an integer. which is calculated by MonitoringHandler. it's the difference between t4 and t1. 
#####MonitoringTimeStamp Date YY/MM/DD/hhmmss
![zzzzz](img/architecture/temps.png)

#### 

TODO from ppt + xls

### Talend compatibility

### Final model
Monitored fields may come from :

* monitored exchange (ex. HTTP : headers, content, or further extracted ex. from content XML / JSON)
* probe execution (ex. OS process id, host name & ip)
* probe configuration (ex. filters on monitored exchanges, setup info ex. environment)

ExchangeEvent :

* ...