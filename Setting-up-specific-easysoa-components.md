### Service registry ([easysoa-model-demo](https://github.com/easysoa/easysoa-model-demo) repository)

The Nuxeo Installation Guide explains how to install and run Nuxeo DM: <http://doc.nuxeo.com/display/DMDOC/Nuxeo+DM+-+Installation+Guide>. After having installed Nuxeo 5.4.1:

 * Copy `lib/` contents to `nuxeo-dm/lib/`
 * Copy `build/` contents to `nuxeo-dm/nxserver/plugins/`

If you're updating from a previous version of the model, please reset all your data by deleting the following folder : `nuxeo-dm/nxserver/data`.

### Discovery by browsing ([easysoa-model-demo](https://github.com/easysoa/easysoa-model-demo) repository)

In order to use this tool, you have to launch a specific HTTP proxy and configure your browser to use it.

* In order to launch the proxy, run the `start-proxy.sh` (or `.bat`) script in the `discovery-by-browsing` folder.
* Launch the web server with the `start-web.sh` (or `.bat`) script (same folder), then browse to http://127.0.0.1:8083/easysoa/core/.

*NOTE: The Nuxeo registry, web proxy, web server and web client are configured to be run on the same machine.*