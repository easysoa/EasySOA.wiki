# Prerequisites
TODO see https://github.com/easysoa/EasySOA/wiki/Releasing-EasySOA and https://github.com/easysoa/EasySOA/wiki/Development-Environment

# Building dependencies : FraSCAti
Note : we'll try to make this part easier or even remove it.

TODO put here FraSCAti build info from https://github.com/easysoa/EasySOA/wiki/Releasing-EasySOA

TODO put here workarounds from https://github.com/easysoa/EasySOA/issues/80

# Building
mvn clean install

Tips :

* when you're still trying to make the build work, don't do tests, by adding the option : -Dmaven.test.skip=true
* when you're sure you're up-to-date on all dependencies, speed it up by going offline, by adding the option : -o

# FAQ
TODO move it here from https://github.com/easysoa/EasySOA/wiki/Developer-FAQ