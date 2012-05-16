## Introduction

Weblounge is based on [Java EE 6.0](http://www.oracle.com/technetwork/java/index.html) and [OSGi](http://www.osgi.org), which means that it will run on any platform with support for a modern Java Runtime and can be deployed to most if not all application containers that are compliant with the [OSGi Enterprise Specification 4.2](http://www.osgi.org/Specifications/HomePage) like [Apache Felix](http://felix.apache.org), [Knopflerfish](http://www.knopflerfish.org) or [Equinox](http://www.eclipse.org/equinox/).

Weblounge comes bundled with Apache Felix 3, but this doesn't mean it can't be intalled in another OSGi container. However, to date there is no proof of concept for such a deployment.

## Prerequisites

### Java Development Kit 6

In order to run Weblounge, you will need a [Java Development Kit 6.0](http://www.oracle.com/technetwork/java/javaee/downloads/index.html) or later. Make sure you have the jdk running and not only the runtime version (jre). `javac -version` will help you verify this.

### Apache Maven 3

Weblounge uses [Apache Maven](http://maven.apache.org) as the build tool, and `mvn -version` should indicate that it is installed and running.

### Weblounge Environment variable

Both building Weblounge from source and running it requires the definition of the environment variable `WEBLOUNGE_HOME`. On Un*x systems, define the following in your shell environment:

`export WEBLOUNGE_HOME=<path to weblounge checkout>`

On Windows, set the environment variable accordingly in the system preferences.

## Checkout and build

Using your favorite git client, checkout the code either from the `master` or the `develop` branch. Master contains releases only, while develop represents the current SNAPSHOT releases.

`$> git checkout git@github.com:entwinemedia/weblounge.git weblounge`

Now build the Weblounge modules by running Maven:

`$> mvn install`

Maven will download required dependencies and then start building the Weblounge artifacts, which will end up in `WEBLOUNGE_HOME/lib/weblounge`. The following output will mark success and indicate that Weblounge is ready.

    [INFO] ------------------------------------------------------------------------
    [INFO] Reactor Summary:
    [INFO] 
    [INFO] Weblounge ......................................... SUCCESS [3.225s]
    [INFO] Weblounge Common API .............................. SUCCESS [11.358s]
    [INFO] Weblounge Common .................................. SUCCESS [26.518s]
    [INFO] Weblounge Content Repository API .................. SUCCESS [3.716s]
    [INFO] Weblounge Cache API ............................... SUCCESS [3.110s]
    [INFO] Weblounge Dispatcher API .......................... SUCCESS [3.073s]
    [INFO] Weblounge Kernel .................................. SUCCESS [8.463s]
    [INFO] Weblounge Content Repository ...................... SUCCESS [15.409s]
    [INFO] Weblounge Bridge .................................. SUCCESS [4.937s]
    [INFO] Weblounge Cache ................................... SUCCESS [5.231s]
    [INFO] Weblounge Preview ................................. SUCCESS [7.116s]
    [INFO] Weblounge Dispatcher .............................. SUCCESS [4.269s]
    [INFO] Weblounge i18n MyGengo Maven Plugin ............... SUCCESS [3.727s]
    [INFO] Weblounge Runtime ................................. SUCCESS [4.657s]
    [INFO] Weblounge Security ................................ SUCCESS [2.042s]
    [INFO] Weblounge Security SQL ............................ SUCCESS [2.602s]
    [INFO] Weblounge System Extensions ....................... SUCCESS [1.143s]
    [INFO] Weblounge Taglibrary .............................. SUCCESS [3.241s]
    [INFO] Weblounge Test Site ............................... SUCCESS [6.014s]
    [INFO] Weblounge UI ...................................... SUCCESS [13.672s]
    [INFO] Weblounge Workbench ............................... SUCCESS [3.146s]
    [INFO] ------------------------------------------------------------------------
    [INFO] BUILD SUCCESS
    [INFO] ------------------------------------------------------------------------
    [INFO] Total time: 2:19.584s
    [INFO] Finished at: Wed May 16 06:59:56 CEST 2012
    [INFO] Final Memory: 39M/265M
    [INFO] ------------------------------------------------------------------------


## Startup

To make sure that Weblounge is started with the right set of parameters, it is recommend to use the start script that can be found in the `bin` directory. There is one for Windows (`start.bat`) and another one for Un*x (`start.sh`). Make sure that the script has execute permissions and the the `WEBLOUNGE_HOME` variable is pointing to your Weblounge installation. 

`$ bin/startup.sh`

Then watch the console fill with log messages telling you that the various Weblounge services are starting. After a few seconds, you should see a prompt, where you can enter `lb` to see the installed bundles:

	weblounge> lb
	START LEVEL 6
           ID|State      |Level|Name
            0|Active     |    0|System Bundle (3.0.4)
            1|Active     |    6|Apache Felix Bundle Repository (1.6.2)
            ...
            6|Active     |    6|Weblounge Cache (3.0.0)
            7|Active     |    6|Weblounge Cache API (3.0.0)
            8|Active     |    6|Weblounge Common (3.0.0)
            9|Active     |    6|Weblounge Common API (3.0.0)
           10|Active     |    6|Weblounge Content Repository (3.0.0)
           11|Active     |    6|Weblounge Content Repository API (3.0.0)
           12|Active     |    6|Weblounge Dispatcher (3.0.0)
           13|Active     |    6|Weblounge Dispatcher API (3.0.0)
           14|Active     |    6|Weblounge Kernel (3.0.0)
           15|Active     |    6|Weblounge Taglibrary (3.0.0)
           16|Active     |    6|Weblounge Preview (3.0.0)
           17|Resolved   |    6|Weblounge Security (3.0.0)
           18|Active     |    6|Weblounge Test Site (3.0.0)
           19|Active     |    6|Weblounge Workbench (3.0.0)
            ...

Make sure all of them are actually listed as either Active or Resolved.

## Access

Weblounge should now be serving requests at [http://localhost:8080](http://localhost:808).

## Stop

Type `stop 0` at the prompt or press `ctrl+c` to shut down Felix.


## Advanced setup

In a production setup, some directories should be configured to reside in read-only locations while others are intended to be writable, i. e. `logs`, `sites-data` and `work`. The following list indicates directories with write access, and the initial scripts should allow for corresponding modifications:

* `WEBLOUNGE_LOG_DIR` is usually configured to `/var/log/weblounge`
* `WEBLOUNGE_CACHE_DIR` is usually configured to `/var/cache/weblounge`
* `WEBLOUNGE_TEMP_DIR` is usually configured to `/var/tmp/weblounge`
* `WEBLOUNGE_SITESDATA_DIR` is usually configured to `/var/lib/weblounge`

Note that the proposed directory locations are tailored to UN*X systems and will be different for flavors of Microsoft Windows.