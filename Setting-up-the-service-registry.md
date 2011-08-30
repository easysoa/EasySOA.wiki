The Nuxeo Installation Guide explains how to install and run Nuxeo DM: <http://doc.nuxeo.com/display/DMDOC/Nuxeo+DM+-+Installation+Guide>. After having installed Nuxeo 5.4.1, you have to build the EasySOA plugins from the **easysoa-model-demo** repository.

* Copy `lib/` contents to `nuxeo-dm/lib/`
* Run `./buildPlugins.sh` (or `.bat`) according to your OS (you will need to have Maven installed)
* Copy `build/target` contents to `nuxeo-dm/nxserver/plugins/`

If you're updating from a previous version of the model, please reset all your data by deleting the following folder : `nuxeo-dm/nxserver/data`.