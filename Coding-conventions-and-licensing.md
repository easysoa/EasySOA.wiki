# Coding conventions and licensing

## Java/Javascript

Same conventions as the default ones in Eclipse, except:

* 4 spaces of indentation instead of a tabulation

(In Eclipse, can be changed by opening **Windows > Preferences...** then going in **Java(Script) > Code style > Formatter** ; there create a **New** one named "easysoa" and **Edit** it to select for **Tab policy** Spaces only", and click on **OK**)

### About line endings

See http://help.github.com/line-endings/

## XML

Same conventions as the default ones in Eclipse, except:

* 2 spaces of indentation instead of a tabulation

(Can be changed in **XML > XML Files > Editor**, there select **Indent using spaces** instead of tabs and update the **Indentation size** as specified above, then click **OK**)

TODO checkstyle maven plugin

## Licensing - The short way

Copy/paste [this header](https://github.com/easysoa/EasySOA/blob/master/easysoa-distribution/licenses/lgpl3_java_header.txt) in every java source file and [this header](https://github.com/easysoa/EasySOA/blob/master/easysoa-distribution/licenses/mit_js_header.txt) in every node.js source file, and replace PROJECT_NAME by the appropriate top level project name (EasySOA Common, EasySOA Registry, EasySOA Proxy, EasySOA Web) or sample name (EasySOA Samples - PureAirFlowers...).

And maintain contributor names in each source code file, for instance in java by using @author comment tags.

## Licensing - The long way

Some utilities to do that in bulk are in [easysoa-distribution/licenses](https://github.com/easysoa/EasySOA/tree/master/easysoa-distribution/licenses).

Top level and samples projects contain full licensing information :

* a LICENSE file filled with the appropriate license text
* if it is a Java project, its root Maven POM file is filled with the appropriate [licensing information](http://maven.apache.org/pom.html#Licenses)

Here are a few licensing guidelines :

* FraSCAti is under the LGPL license, which is common for OW2 middleware. Therefore middleware code using FraSCAti will be licensed [under the LGPL](http://www.gnu.org/licenses/gpl-howto.html) as well. There is a small amount of other middleware code (for instance samples only relying on Apache-licensed CXF), so in order to stay simple it will be licensed the same way for now.
* Nuxeo is mostly under the LGPL license. Therefore middleware code using Nuxeo will be licensed under the LGPL as well. Nuxeo's Core is moving to the EPL & Eclipse, which might at some point prove interesting by allowing to do the same at the price of more segmented library dependencies.
* node.js core and [most](https://github.com/visionmedia/express) [community](https://github.com/senchalabs/Connect) libraries are under the [MIT license](http://www.opensource.org/licenses/mit-license.php), which is appropriate for infrastructure written in a script language. Therefore code written for the node.js platform can be licensed under the MIT license as well.

Licenses of a few dependencies :

* [LGPL](http://www.gnu.org/copyleft/lesser.html)-licensed : FraSCAti, Nuxeo, [SOAPUI](http://www.soapui.org/Developers-Corner/soapui-license.html), [Sonar](http://www.sonarsource.org/support/license/) (prospective)
* Apache-licensed : CXF, [Jetty](http://docs.codehaus.org/display/JETTY/Jetty+Wiki)
* BSD-licensed : [EasyWSDL](http://easywsdl.ow2.org/license.html)
* EPL-licensed : Nuxeo Core / Eclipse EPR "Apricot", [Jetty](http://docs.codehaus.org/display/JETTY/Jetty+Wiki)
* MIT-licensed : node.js, connect