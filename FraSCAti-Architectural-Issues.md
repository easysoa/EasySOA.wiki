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

## SCA application isolation in FraSCAti

FraSCAti allows to load each SCA application into a separate class loader.
This is useful when SCA applications contain classes with same names.

```xml
// Instantiate FraSCAti
FraSCAti frascati = FraSCAti.newFraSCAti();
// Get its composite manager.
org.ow2.frascati.assembly.factory.api.CompositeManager compositeManager = frascati.getCompositeManager();

URL urlToJarOfAnScaApplication = new URL("file://..../...jar");
// Create a processing context with a new url class loader containing the jar
ProcessingContext processingContext = compositeManager.newProcessingContext(urlToJarOfAnScaApplication);
// Process the composite
domain.processComposite(new QName("nameOfTheScaComposite"), processingContext);
```

Warning: The JAR must not be in the classpath running FraSCAti, e.g., with Maven don't not declare a dependency to the jar.

**Question** mdutoo to pmerle : and what about shared libraries, ex. java business interfaces ? (One solution being not sharing business code but only (WSDL) service definitions)
