## Prerequisites

Instructions to setup these applications (including Git) are detailed on [this page](https://github.com/easysoa/easysoa-model-demo/wiki/Development-Environment). In short, you will need:

* Sun's 1.6 Java JDK
* Maven 2
* [Buildr][1]
* [Nuxeo DM][4] 5.4.1 (with Derby as a database, which is usually set by default)
* [node.js](http://nodejs.org/)

Please note that for now, it is only known to work on Linux, due to troubles installing Buildr on Windows.

## Set up

You will need to clone several repositories in the same folder (including this one). At least three repositories are needed, according to [which version of the demo you want to build](EasySOA repositories).

## Building the distribution / releasing EasySOA
   
### Build and run

Modify the `build.yaml` file constants according to your config, then run the following command, from the `easysoa-demo-dist` folder:

    buildr buildall packageall
    
To launch EasySOA, type these commands:

    cd easysoa
    ./run.sh

### Build and package release

Modify the `build.yaml` file constants according to your config (especially the Nuxeo path, since Nuxeo is not included in our repositories). Then, run the following command, from the `easysoa-demo-dist` folder:

    buildr buildall packageall tgz
 
## Task list

### Global tasks

* `buildr buildall` builds all needed projects
* `buildr packageall` creates an EasySOA folder including all components
* `buildr tgz` creates a tar.gz from the EasySOA package

### Specific tasks

* `buildr nx_mvn` builds all Nuxeo bundles
* `buildr nx_dist` deploys Nuxeo bundles to the Nuxeo plugins folder
* `buildr nx_clean` cleans all Nuxeo bundles
* `buildr paf_mvn` builds PAF CXF server and service proxy
* `buildr esper` builds the event processor based on Esper
* `buildr trip` builds the "Trip" demo SOA

[1]: http://buildr.apache.org/
[2]: https://github.com/easysoa/easysoa-model-demo
[3]: https://github.com/easysoa/easysoa-demo-pureAirFlowers-proxy
[4]: http://www.nuxeo.com/en/products/document-management
[5]: http://nodejs.org/
