# Setting up the service registry

This article explains how to set up a service registry instance without using the full release.

The [Nuxeo Installation Guide](http://doc.nuxeo.com/display/DMDOC/Nuxeo+DM+-+Installation+Guide) explains how to install and run Nuxeo DM. After having installed Nuxeo 5.5, you have to get a copy of the EasySOA repository (`git clone git://github.com/easysoa/EasySOA.git`, see [this page](Development Environment) for installing Git) and install the EasySOA plugins:

## Without Buildr

* Make sure [Maven](http://maven.apache.org/download.html#Maven_2.2.1) is installed.
* Run `mvn clean install` from the `easysoa-common` folder.
* Run `mvn clean install` from the `easysoa-registry` folder.
* Copy the `easysoa-registry/nuxeo-packaging/target` contents to the root of your Nuxeo folder.

## With Buildr
If you have set up a complete [Development Environment](Development Environment), you can also run `buildr nx_mvn nx_dist` from the `easysoa-distribution` folder. (Note: `buildr nx_mvn nx_dist test=no` to skip tests, `buildr nx_mvn nx_dist test=no offline=yes` is even faster when everything is in your local repo)

# Updating from a previous version

If you're updating from a previous version of the model, please reset all your data by deleting the following Nuxeo folder : `./nxserver/data`.
