This is an output of [#65](https://github.com/easysoa/EasySOA/issues/65) "Service discovery by parsing implementation source code".

## sonar architecture
sonar is

* a plugin aggregator (findbugs...)
* but also a core code analysis engine : squid http://www.developpez.net/forums/d922355/general-developpement/conception/usine-logicielle/qualimetrie/sonar-squid/

### sonar architecture - core engine : squid
* api http://www.sonarsource.org/docs/2.0/apidocs/org/sonar/squid/Squid.html
* replaces ncss because unmaintained & not java 5 compatible http://javancss.codehaus.org/ , improves ncss on areas such as comments http://jira.codehaus.org/browse/SONAR-765
* both source & bytecode
* requires sonar to work & tightly bound, impossible to use it separately http://www.developpez.net/forums/d922355/general-developpement/conception/usine-logicielle/qualimetrie/sonar-squid/

### sonar architecture - metrics

sonar-core-plugin :

* CorePlugin : hooks all extensions in
* an extension implements (Server)Extension and various business interfaces (ex. Chart, Metrics)
 * ex. UserManagedMetrics implements api.measures.Metrics and api.ServerExtension

sonar-plugin-api :

* measures.Measure has name, value, a few variations...
* measures.CoreMetrics defines NCLOC, nb of files...

sonar-squid-java-plugin :

* bridges.Bridge interface has visitor methods : onFile(), onClass(), onMethod()...
* all impls created in bridges.BridgeFactory
* bridges.CopyBasicMeasuresBridge copies squid metrics to sonar ones
* ast.JavaAstScanner : here all AST visitors are plugged in getVisitorClasses()
 * ex. KLOC visitor ast.visitor.LinesOfCodeVisitor uses Source to get metric
 * ex. ClassVisitor measures nb of class, itf, abstract in visitToken()

sonar-ws-client :

provides & query metrics, rules...

**TODO** how to add nb ws metric :

* create a new AstVisitor, look at annotations in onClass(), hack JavaAstScanner to hook it in
* then either call EasySOA directly
* or hack create another bridge to put it in sonar and hack BridgeFactory to put it in, ?? hack CoreMetrics / implement a new ServerExtension, hack UI (?) or do something like CustomMeasuresWidget


### sonar architecture - coding rules
* sonar-check-api
* check.Rule
* sonar-findbugs-plugin :
* FindbugsSensor parses findbugs report, creates & saves Violations in sonar SensorContext

**TODO** How to extend them :

* 1. Checkstyle or PMD conf
* 2. Sonar Rule api http://docs.codehaus.org/display/SONAR/Extend+coding+rules


## sonar plugins

### sonar plugins - test coverage
* cobertura (default)
* jacoco http://docs.codehaus.org/display/SONAR/JaCoCo+Plugin http://www.eclemma.org/jacoco/index.html
* emma (also within a single line filtering) http://docs.codehaus.org/display/SONAR/Sonar+Emma+Plugin http://emma.sourceforge.net/

### sonar plugins - architecture
* sonarj : design conformance http://docs.codehaus.org/display/SONAR/SonarJ+Plugin
* total quality : combines metrics http://docs.codehaus.org/display/SONAR/Total+Quality+Plugin
* quality index : same http://docs.codehaus.org/display/SONAR/Quality+Index+Plugin



## other code processors
* generic http://spoon.gforge.inria.fr/SpoonVSuite/Main , samples (visitor...) http://spoon.gforge.inria.fr/Spoon/Examples
* bugs http://findbugs.sourceforge.net/
* code review, flexible http://www.hammurapi.com/dokuwiki/doku.php/products:hammurapi:start

<a name="mka" />**2012.06.29 @mkalam-alami update**

* [Enunciate](http://enunciate.codehaus.org/): Generates documentation & clients for web services. Uses [apt-jelly](http://apt-jelly.sourceforge.net/) for annotation processing.
* [Qdox](http://qdox.codehaus.org/): Javadoc parser, can parse annotations/comments/etc, quite simple, not updated since 2010 but still has active members (a v2.0, with support of Java 1.7 is on its way). Used by Maven to parse code during plugins generations. (**@mkalam-alami**'s preference for "code discovery")
* [JavaParser](http://code.google.com/p/javaparser/): Java 1.5 code parser, not very active anymore.
* [Parboiled](https://github.com/sirthias/parboiled/wiki): Generic grammar-based parser, has a maintained, Java 1.6-compatible grammar, except it doesn't parse the comments (can be fixed by tweaking the grammar). Recent, with active community.
* [ANTLR](http://www.antlr.org/): Parser generator, grammars are available for Java 1.6, but seems quite complex to use (Parboiled claims to be a good balance between 'hacky Regexps' & full-blown parser generators such as ANTLR).