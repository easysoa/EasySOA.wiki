## Monitoring architecture

### Goals
 
This page talks about the monitoring authentication provided by our system and the nuxeo authentication which is need to get some nuxeo's informations. 
* Enumerate all the authentication architectures availables to provide a secure system
* Consider the inconvenience and the advantages of the nuxeo authentication platform and our rails application possibilities
* And choose the best one to provide a flexibe and secure system

### Three alternatives

We have three alternatives for the monitoring authentication system: 
#### Single sign on 
#### Database based

![zzzzz](second_alternative_for_monitoring_authentication_system.png) 
#### Session based

The third alter alternative is a little bit like the second one except the fact that in this case after the user's connection in the rails application the application get from Nuxeo a new access-token and save it (session browser/cookie). So this alternative provide one access-token for one connection and check if both applications(Nuxeo and rails application) have the same current user linked.

![zzzzz](third_alternative_for_monitoring_authentication_system.png)

There is some important step which are not mentioned in this schema. After the fourth step the Controller save the request token in the user session and it  does the same after the sixth step with the access token.