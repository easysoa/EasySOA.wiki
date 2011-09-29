# Setting up the service registry

The Nuxeo Installation Guide explains how to install and run Nuxeo DM: <http://doc.nuxeo.com/display/DMDOC/Nuxeo+DM+-+Installation+Guide>. After having installed Nuxeo 5.4.2, you have to build the EasySOA plugins from the **easysoa-model-demo** repository.

# Without Buildr

* Make sure [Maven](http://maven.apache.org/download.html#Maven_2.2.1) is installed.
* Run `mvn clean install` from the `easysoa-common` folder (you will need to have Maven installed).
* Run `mvn clean install` from the `easysoa-registry` folder.
* Copy the `easysoa-registry/target` contents to the root of your Nuxeo folder.

# With Buildr
If you have set up a complete [Development Environment](Development Environment), you can also run `buildr nx_mvn nx_dist` from the `easysoa-distribution` folder.

# Updating from a previous version

If you're updating from a previous version of the model, please reset all your data by deleting the following Nuxeo sfolder : `./nxserver/data`.
