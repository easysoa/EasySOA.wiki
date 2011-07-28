## FraSCAti startup

**Problem :** Instantiation of component fails. FraSCAti throws Factory Exception (Or a ProcessorException) and the deep cause is a ClassNotFoundException (eg : org.ow2.frascati.implementation.velocity.ImplementationVelocityFCscaPrimitiveFC43bfeb92).
This is because the real time compiler (Eclipse JDTcore) is not enabled.

**Solution :** To avoid this problem, you have to add the Frascati runtime factory dependency in the project POM.
eg : 
```xml
<dependency>
    <groupId>org.ow2.frascati</groupId>
    <artifactId>frascati-runtime-factory</artifactId>
    <version>1.5-SNAPSHOT</version>
</dependency>
```


## [[FraSCAti in Nuxeo Alternatives]]
See [[FraSCAti in Nuxeo Alternatives]].