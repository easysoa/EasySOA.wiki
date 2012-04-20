## Monitoring architecture

The EsaySOA Monitoring  will process like this:


The Proxy will handle all the calls and give them to the Handler Manager. This one will call all these Handle component which implements the same java interface named HandlerManager. It will be possible for the user to add his own component by adding it from java code or adding the component in the appropriate composite file.
The three handlers predefined are RecordHandler, EventHandler and MonitoringHandler.

### RecordHandler
 The work of this handler is exclusively to record the calls for replaying.

### EventHandler
This one is use for the count the event. the rest of this role is not defined yet.

### 

le proxy enverra les appels au handlermanager(frascati component) qui aura pour but d'appeller une liste de component (RecordHandler, EventHandler et MonitorignHandler qui implemente la même interface HandlerManager). On pourra ajouter d'autres handler dans cette liste. les 3 handlers dejà defini auont les roles suivant: le recordhandler aura pour but d'enregistrer kes appels afin de les rejouer. le event handler.... le monitoring handler va generer les données liées aux appels pour les donner à easifab.

## Monitoring event model

### EasiFab / Jasmine needs

TODO from ppt + xls

### Talend compatibility

### Final model
Monitored fields may come from :

* monitored exchange (ex. HTTP : headers, content, or further extracted ex. from content XML / JSON)
* probe execution (ex. OS process id, host name & ip)
* probe configuration (ex. filters on monitored exchanges, setup info ex. environment)

ExchangeEvent :

* ...