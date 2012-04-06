# Runtime management

TODO

## Runtime configuration

```xml
<extension target="org.easysoa.runtime.service.RuntimeManagementService" point="runtimeServers">
    <runtimeServer>
      <name>Test Server</name>
      <type>copyPasteServer</type>
      <properties>
        <property name="path">./nxserver/nuxeo.war/testServer</property>
      </properties>
    </runtimeServer>
  </extension>
  <extension target="org.easysoa.runtime.service.RuntimeManagementService" point="deployableProviders">
    <deployableProvider>
      <name>EasySOA Maven Repository (Nuxeo.org)</name>
      <type>mavenRepository</type>
      <properties>
        <property name="url">http://maven.nuxeo.org/nexus/content/groups/easysoa/</property>
      </properties>
    </deployableProvider>
  </extension>
```

[[/img/runtimeManagement/setRuntime.png]]

## Setting the required deployables

[[/img/runtimeManagement/setDeployables.png]]
[[/img/runtimeManagement/viewDeployables.png]]

## Runtime control

[[/img/runtimeManagement/controlRuntime.png]]