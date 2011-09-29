## Prerequisites

Instructions to setup these applications (including Git) are detailed on [this page](https://github.com/easysoa/easysoa-model-demo/wiki/Development-Environment). In short, you will need:

* Sun's 1.6 Java JDK
* Maven 2
* [Buildr][1]
* [Nuxeo DM][4] 5.4.2 (with Derby as a database, which is set by default)
* [node.js](http://nodejs.org/)

Please note that for now, it **only works on Linux**. It might work on Windows with Cygwin, but it has not been tested at the moment.

## Building the distribution / releasing EasySOA

### Build and run

After having clone the EasySOA repository, copy the `easysoa-distribution/build.yaml` configuration file to `~/.buildr/settings.yaml` and edit it at will (make sure the Nuxeo and node paths are valid), then run the following command from the `easysoa-distribution` folder:

    buildr buildall packageall
    
To launch EasySOA, type these commands:

    cd easysoa
    ./run.sh

### Build and package release

The set up is the same as above, but instead run the following command, from the `easysoa-distribution` folder:

    buildr buildall packageall tgz
 
## Task list

### Global tasks

* `buildr buildall` builds all needed projects
* `buildr packageall` creates an EasySOA folder including all components
* `buildr tgz` creates a zip from the EasySOA package

### Specific tasks

This help is available from the command line, by typing `buildr help`.

    buildall                       # Builds all needed projects
    nx_clean                       # Cleans all registry components
    nx_dist                        # Deploys registry components
    nx_mvn                         # Builds registry components using Maven
    package                        # Create packages
    packageall                     # Creates the EasySOA package
    paf                            # Builds PAF CXF server
    proxy                          # Builds the Esper & Light proxies
    release                        # Make a release
    test                           # Run all tests
    test:failed                    # Run failed tests
    tgz                            # Creates the EasySOA package
    travel                         # Builds the Smart Travel demo and its backup services

[1]: http://buildr.apache.org/
[2]: https://github.com/easysoa/easysoa-model-demo
[3]: https://github.com/easysoa/easysoa-demo-pureAirFlowers-proxy
[4]: http://www.nuxeo.com/fr/telechargements/telechargez-dm-formulaire/download-zip
[5]: http://nodejs.org/
