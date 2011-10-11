# Coding conventions

## Licensing header

Copy/paste this header in every source file:

    TODO

Here are a few licensing guidelines :

* FraSCAti is under the LGPL license, which is common for OW2 middleware. Therefore middleware code using FraSCAti will be licensed under the LGPL as well. There is a small amount of other middleware code (for instance samples only relying on Apache-licensed CXF), so in order to stay simple it will be licensed the same way for now.
* Nuxeo is mostly under the LGPL license. Therefore middleware code using Nuxeo will be licensed under the LGPL as well. Nuxeo's Core is moving to the EPL & Eclipse, which might at some point prove interesting by allowing to do the same at the price of more segmented library dependencies.
* node.js core and most community libraries are under the [MIT license](http://www.opensource.org/licenses/mit-license.php), which is appropriate for infrastructure written in a script language. Therefore code written for the node.js platform can be licensed under the MIT license as well.

Licenses of a few dependencies :

* LGPL-licensed : FraSCAti, Nuxeo, [SOAPUI](http://www.soapui.org/Developers-Corner/soapui-license.html)
* Apache-licensed : CXF, [Jetty](http://docs.codehaus.org/display/JETTY/Jetty+Wiki)
* BSD-licensed : [EasyWSDL](http://easywsdl.ow2.org/license.html)
* EPL-licensed : Nuxeo Core / Eclipse EPR "Apricot", [Jetty](http://docs.codehaus.org/display/JETTY/Jetty+Wiki)

## Java/Javascript

Same conventions as the default ones in Eclipse, except:

* 4 spaces of indentation instead of a tabulation

(In Eclipse, can be changed by opening **Windows > Preferences...** then going in **Java(Script) > Code style > Formatter** ; there create a **New** one named "easysoa" and **Edit** it to select for **Tab policy** Spaces only", and click on **OK**)

## XML

Same conventions as the default ones in Eclipse, except:

* 2 spaces of indentation instead of a tabulation

(Can be changed in **XML > XML Files > Editor**, there select **Indent using spaces** instead of tabs and update the **Indentation size** as specified above, then click **OK**)

TODO checkstyle maven plugin