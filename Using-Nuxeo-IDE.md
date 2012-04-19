# Using Nuxeo IDE

Nuxeo provides an Eclipse plugin that allows to launch server/deploy & hot reload projects easily. See [this page](http://doc.nuxeo.com/display/IDEDOC/Getting+started+with+Nuxeo+IDE) for the complete documentation.

## Set up

1. Install the plugin thanks to this update site: **http://community.nuxeo.com/static/nuxeo-ide/stable/site/**
2. Download the Nuxeo SDK from [this adress](community.nuxeo.com/static/latest-release/nuxeo,sdk,zip) ([doc](http://doc.nuxeo.com/display/IDEDOC/Setting+up+a+Nuxeo+SDK)) and unzip it
3. Build the *easysoa-registry* projects, and copy the contents of **easysoa-registry/nuxeo-packaging/lib/** to **(SDK_FOLDER)/lib** <a href="#wiki-1">(1)</a>
4. Add the SDK to Eclipse thanks to **Window > Preferences > Nuxeo > Nuxeo SDK**
5. Open the Nuxeo perspective from Eclipse
6. Convert the registry bundles projects to Nuxeo projects (easysoa-registry-web must be set as a Seam project) <a href="#wiki-2">(2)</a>
6. On the Nuxeo Server view, click the "Select projects" icon and create a "Deployment configuration" with all of the custom bundles you want to deploy (see below). Note: if your bundles require other non-default one that you don't want to hot-reload, you'll have to copy them manually to **(SDK_FOLDER)/nxserver/bundles**.

![IDE2](img/nuxeoide/ide2.png)

<a name="1"></a>**(1)** You'll need to do this step each time you edit a project used as a library, unless you make Nuxeo manage the libraries itself. In order to do that, go to **Window > Preferences > Nuxeo > Nuxeo User Libraries** and add **easysoa-registry/nuxeo-packaging/lib/XXX.jar** for each library:

![IDE1](img/nuxeoide/ide1.png)

<a name="2"></a>**(2)** If you're using m2eclipse, you might need to remove and the restore the Maven nature of the projects to let the Maven Dependencies work again.


## Building/launching

* Build the projects with either:
  * From easysoa-distribution: `buildr nx_mvn` (options: `test=no offline=yes`)
  * From easysoa-registry: `mvn clean install` (options: `-DskipTests=true -o`)
* From Eclipse, under the "Nuxeo Server" view, press the **Start the server [in debug mode]** icon. The server is then available at http://localhost:8080
* After editing the projects, re-build the registry and press the **Reload projects on server** icon to hot-reload

### Debugging

By default, launching the server in debug mode will make Nuxeo listen for remote debugging on the 8000 port. This can be changed at **Window > Preferences > Nuxeo > Run/Debug**.

## Using the Nuxeo IDE: Encountered issues

### Configuration

* It is impossible to add several libraries at once on "Nuxeo User Libraries" form, which is not practical.
* Issues during "easysoa-registry" import:
  * Error when deploying Seam projects (here easysoa-registry-web): "src/main/seam" was missing from the build path. I had to move the sources to "src/main/seam", while letting both "src/main/java" and "src/main/seam" on the build path.
  * m2e-managed dependencies disappear after Nuxeo project conversion (solution: disable Maven nature, then convert back to Maven project)
  * Other m2e compatiblity issue: since m2e doesn't support the "build-helper-maven-plugin" use to specify several build paths, it does not list "src/main/seam" as a sources folder, making the Nuxeo plugin throw an error on start up (*"src/main/seam" is not on it's project's build path*) - despite the path being actually right in the POM.
* *Minor thing:* It seems like the plugin can only deploy Nuxeo projects, why does it list everything under Deployment Configurations? I didn't know I had to convert every project I want to deploy. (only solution = add "src/main/seam" manually to the build path after every "Maven > Update Configuration")

### Launch

* When the project deployment fails on Nuxeo startup (e.g. Seam build path error), launch is not aborted, and cannot be stopped until the server is fully started. Also, when (re)loading the projects hangs (1), Nuxeo cannot be stopped or anything (only solution = Restart Eclipse).
* *Minor thing:* It seems like the EasySOA branding contributions are not taken in account by the SDK version of Nuxeo. Exact same plugins + libs work fine on a normal Nuxeo CAP(+DM+SC), but not on the SDK. Apart from the branding, I didn't see yet any functional differences between the two though.

(1) Happened when easysoa-registry-web had an OK build path but the Beans were still under "src/main/java", and a few other cases.