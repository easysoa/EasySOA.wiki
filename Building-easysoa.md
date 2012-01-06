# Prerequisites
TODO see https://github.com/easysoa/EasySOA/wiki/Releasing-EasySOA and https://github.com/easysoa/EasySOA/wiki/Development-Environment

# Building dependencies : FraSCAti
Note : we'll try to make this part easier or even remove it.

TODO put here FraSCAti build info from https://github.com/easysoa/EasySOA/wiki/Releasing-EasySOA

TODO put here workarounds from https://github.com/easysoa/EasySOA/issues/80

# Building

## Without tests
First whithout tests, so it's speedier and focuses on getting all dependencies :
```mvn -Dmaven.test.skip=true clean install```

When you're sure you're up-to-date on all the dependencies, you can speed it up by going offline using the -o option :
```mvn -o -Dmaven.test.skip=true clean install```

## With all tests
**CAUTION currently broken**
```mvn clean install```

## Running and debugging an individual test :
The easiest is to start the test from within Eclipse.

However it may not work in Windows because of the classpath being too long. In this case, use maven to start it, including in debug mode, as below.

Go in the test's project directory, ex.
```cd easysoa-proxy/easysoa-proxy-core/easysoa-proxy-core-httpdiscoveryproxy```

And use the -Dtest option, ex.
```mvn -Dtest=FullMockedDiscovery* clean install```

Or to start it in debug mode :
TODO see links

# FAQ
TODO move it here from https://github.com/easysoa/EasySOA/wiki/Developer-FAQ