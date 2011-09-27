### How do we store the services definitions for REST/Light services?

**Problem:** The first EasySOA Light demo embeds a solution to build an interface to use SOAP services, by applying an XSL transformation to the WSDL. How can we deal with REST services, where the service definition is often not formatted? What about the EasySOA Light services, that have been created by scripting, or even with point and click UI?

**Possible solutions:** TODO

**HTML Form generator:** FIrst solution was to use a XSLT file to transform a WSDl file in an HTML Form. This solution works but has some disadvantages. For instance, it is not possible to work with templates.

An other solution is to use Java api's to parse a WSDl file coupled with one (or severeval) velocity template(s).

Here is a list of WSDL parser :

- EasyWSDl : There is 2 versions. Version 2.x developped in the OW2 consortium and version 3.x developped by petal team. Version 2 can work with WSDl 1.1 and 2.0. Version 3 can only work with WSDL 1.1 for the moment. It will be able to work with WSDL 2.0 but when ? Big changes between V2.x and V3.x in the package name, some classes have been removed.

- Apache Woden : Only works with WSDL 2.0, a compatibility with WSDL 1.1 will be implemented but when ? A solution will be to transform a WSDL 1.1 in WSDl 2.0 with an XSLT file found (http://www.w3.org/2006/02/wsdl11to20.xsl) before to work with Woden. Last update in february 2011 (Version 1.0M9)

- WSDl4j : Only for WSDL 1.1.

- Membrane SOA Model : On the official site, not a lot of documentation. Where to get the api jar ? Just a demo on a zip package. Don find if it is compatible with WSDL 1.1 or/and WSDL 2.0.

- Oracle WSDl parser : Oracle product only available with JDevelopper ...



...