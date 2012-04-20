## Monitoring architecture

The EsaySOA Monitoring  will process like this:

![zzzzz](img/architecture/monitoringachitecture.png)

* The Proxy will handle all the calls and give them to the Handler Manager.
* This one will call all these Handler components which implement the same java interface named HandlerManager. It will be possible for the user to add his own component by adding it from java code or adding the component in the appropriate composite file.

The three handlers predefined are RecordHandler, EventHandler and MonitoringHandler.

### RecordHandler

The work of this handler is exclusively to record the calls for replaying. **TODO** see how we go from there to templatized replay, assertions and simulation.

### DiscoveryHandler TODO rename
This one does service discovery by monitoring : it counts service call events and registers services in EasySOA Core along with their callers (service reference). NB. We may add other information if it appears necessary.

### EventHandler

This one will allow to call other services that have registered EventListeners.

### MonitoringHandler

This handler's role is to generate web services calls's informations(SOALatency, responseTime...) for EasiFab's SOA monitoring feedback loop. It embeds a Jasmine Collector that puts monitoring events in the Jasmine event database.

## Monitoring event model

### EasiFab / Jasmine needs
For their own treatments they need some information which are divised in two categories. Some are available directly when monitoring exchanges, and others have to be computed afterwards by aggregating several exchange monitoring events, which have to be still available :

* either in MonitoringHandler memory or embedded database like Talend. Limitations: can't aggregate events across several MonitoringHandlers and proxies, can only do simple aggregations (even correlating request and response can be hard in the case of an asynchronous message)
* or in an external dedicated database like Jasmine's

#### Data that have to be computed by aggregating events:
* SOALatency : It's an integer, which is computed by MonitoringHandler. It's the result of this calcul: t2-t1+t4-t3. Has to be computed in an external database, since those values come from several MonitoringHandlers. However (t4-t1) and (t3-t2) could be computed in memory by each MonitoringHandler, if request and response are correlated.
* ResponseTime : It's an integer, which is computed by MonitoringHandler. It's the difference between t4 and t1.

![zzzzz](img/architecture/temps.png)

#### Data that have to be stored and made available in memory:
* MI_OPERATION_NAME	 (Talend)
type: varchar	 Descrition: Service operation name of event creator
* SourceTimeStamp (Jasmine)
type: Date(YY/MM/DD hhmmss) Description: These are the data in the input file of JASMINe's Collector.

##### Questions about timestamps and aggregation
* source timestamp is equals to event collection / monitoring timestamp if individual events are put synchronously in Jasmine database. **=> are they ? or rather several at a time (event list, more efficient) ?**
* The monitoring TimeStamp depends on which computer it comes from. We tought it would be a problem because for the SOALatency we use the datetime of the two computers which send and receive the request. There is no problem about the result's fiability because it's not the datetime which matters but the time  between the emission and the reception of a call, so t4 - t1 will be correct because these datetimes are calculated in the same computer which send the request and receive the answer, this logic is also true for the SOALatency because t2-t1+t4-t3 equals (t4-t1)+(t2-t3) and we remark that (t2-t3) is calculated by the same computer.
* Another problem is about the t2 and t3 values, because t1 and t4 are calculed in one java virtual machine but t2 and t3 in another one. So one of the two part(client or provider) would give their datetime's information to the other one for the SOALatency calcul. **=> should we emit 4 events (simpler) and let them be aggregated in Jasmine, or should we already aggregate request and response on both sides ?**
* finally, **who computes their mean value (only Jasmine can ?!)**, so we can collect "one QoSEvent every second" ?
* other, higher-level monitoring events are computed in Jasmine by rules : ServiceEvent, ServiceState

### Questions about identification & correlation
* unique identification of service endpoint in chosen deployment configuration : endpoint url is not enough, IP is required (and not loopback's 127.0.0.1) ; hostname is nice to have ; deployment configuration can be identified by System and Environment (see model)
* request to response correlation : done by the Proxy service engine. Asynchronous message responses should be correlated through requests by using the engine's appropriate programming model, ex. using Java Futures in [JAXWS / CXF](http://cxf.apache.org/docs/developing-a-consumer.html).
* message correlation across client and server : done at protocol level. HTTP (**priority**) : a dedicated header put by the consumer probe at emission, read by the provider probe at reception etc. SOAP (later) : could be the standard [WSA-Adressing's MessageId](http://www.w3.org/TR/ws-addr-soap/)
* correlation between several messages of a same process : custom correlated id has to be put in protocol by service engine (just like message id), and forwarded (or not) according to process perimeter (delimited by process engine, ex. Talend flow => FLOW_ID, Bonita workflow...)

### Questions about 

### Talend compatibility
see example http://jira.talendforge.org/browse/TESB-1682

### Final model
Monitored fields may come from :

* monitored exchange (ex. HTTP : headers, content, or further extracted ex. from content XML / JSON)
* probe execution (ex. Java context information (security : Principal, transaction), OS process id, host name & ip)
* probe configuration (ex. filters on monitored exchanges, setup info ex. environment) : probe identity (what it probes)

ExchangeEvent :

* ...