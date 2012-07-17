## Summary

1. [Building and packaging EasySOA](#wiki-1)
  1. [Prerequisites](#wiki-11)
  2. [Build and run](#wiki-12)
  3. [Build and package release](#wiki-13)
  4. [Buildr task list](#wiki-14)
2. [Release process](#wiki-2)
  1. [Github repository](#wiki-21)
  2. [Archive construction & deployment](#wiki-22)
  3. [Post-release changes](#wiki-23)

## <a name="1" />Building and packaging EasySOA

### <a name="11" />Prerequisites

Instructions to setup these applications (including Git) are detailed on [this page](https://github.com/easysoa/EasySOA/wiki/Development-Environment). In short, you will need:

* Sun's 1.6 Java JDK
* Maven 2
* [Buildr][1]
* [Nuxeo DM][4] 5.5 (with Derby as a database, which is set by default)
* [node.js](http://nodejs.org/)

Please note that for now, it **only works on Linux**. It might work on Windows with Cygwin, but it has not been tested at the moment.

### <a name="12" />Build and run

After having the EasySOA repository cloned, copy the `easysoa-distribution/build.yaml` configuration file to `~/.buildr/settings.yaml` and edit it at will (make sure the Nuxeo and node paths are valid), then run the following command from the `easysoa-distribution` folder:

    buildr buildall packageall test=no
    
To launch EasySOA, type these commands:

    cd easysoa
    ./run.sh

### <a name="13" />Build and package release

The set up is the same as above, but instead run the following command, from the `easysoa-distribution` folder:

    buildr buildall packageall tgz test=no
 
### <a name="14" />Buildr task list

#### Global tasks

* `buildr buildall` builds all needed projects
* `buildr packageall` creates an EasySOA folder including all components
* `buildr tgz` creates a zip from the EasySOA package

#### Options

* `test=no` Skip all Maven tests
* `offline=yes` Run the Maven tasks offline (faster if everything is in your local repository already)

#### Specific tasks

This help is available from the command line, by typing `buildr help`.

    buildall                       # Builds all needed projects
    nx_clean                       # Cleans all registry components
    nx_dist                        # Deploys registry components
    nx_mvn                         # Builds registry components using Maven
    packageall                     # Creates the EasySOA package
    paf                            # Builds PAF CXF server
    proxy                          # Builds the Esper & Light proxies
    release                        # Make a release
    tgz                            # Creates the EasySOA package
    travel                         # Builds the Smart Travel demo and its backup services

[1]: http://buildr.apache.org/
[2]: https://github.com/easysoa/easysoa-model-demo
[3]: https://github.com/easysoa/easysoa-demo-pureAirFlowers-proxy
[4]: http://www.nuxeo.com/fr/telechargements/telechargez-dm-formulaire/download-zip
[5]: http://nodejs.org/

## <a name="2" />Release process

### <a name="21" />1. Github repository

* Make sure all issues are either closed or postponed to another milestone
* Make sure the wiki is up-to-date
* Use `git tag easysoa-[demo-]XXX` to tag the last release commit, and push it with `git push origin --tags`

### <a name="22" />2. Archive construction & deployment

* Package EasySOA with `buildr buildall packageall tgz test=no`
* Upload the archive to EasySOA.org
* Update the "Download" page, then make a release post ("Release" category)

### <a name="23" />3. Post-release changes

* Use the `updateVersion.sh` script from `easysoa-distribution/` to update all of the POMs to the next version number
* Update manually the .sh and .bat scripts, and the default "build.yaml" file
