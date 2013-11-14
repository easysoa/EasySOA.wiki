Discovery by Browsing allows to automatically extract known services, implementations and consumptions from source code (for now, Java) by analyzing it at compilation time (for now, Maven).

Here is some information it extracts about service implementations, as seen in the Service Browsing UI :

[[img/20131112_release/easysoa_fct_outils_implementation.png]]

Here are a few resources :
* [source code](https://github.com/easysoa/EasySOA-Incubation/tree/master/easysoa-discovery-code-mavenplugin)
* [plugin documentation](https://github.com/easysoa/EasySOA-Incubation/blob/master/easysoa-samples/easysoa-samples-axxx/axxx-dps-apv/README.md)
* [sample configuration](https://github.com/easysoa/EasySOA-Incubation/blob/master/easysoa-samples/easysoa-samples-axxx/axxx-dps-apv/pom.xml) taken from the [[AXXX Use Case]]
* simpler sample : [1](https://github.com/easysoa/EasySOA-Incubation/tree/master/easysoa-samples/easysoa-discovery-code-sample) & [2](https://github.com/easysoa/EasySOA-Incubation/tree/master/easysoa-samples/easysoa-discovery-code-sample-itf)