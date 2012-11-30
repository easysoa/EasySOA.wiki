Things to do in cas of FraSCAti internal components version migration :

- Check the EasySOA POM's files if the version of migrated FraSCAti components are registered and change them if needed.
- Check in the pom's files if the the groupID and the artifactId of components dependencies and change them if needed.
- Check if the Inria repository is updated with the new version of components. The Inria repository can be slow.

Most of the FraSCAti internal components are referenced as depedencies in the following EasySOA modules : 
- nuxeo-frascati
- easysoa-remote-frascati

