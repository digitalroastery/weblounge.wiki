## Prerequisites

Weblounge is based on Java EE 6.0 and OSGi, which means that it will not only run on many platforms but is also type safe, written for the server side and can be deployed to most if not all container that are compliant with the OSGi specification 4.1 like Apache Felix, Knopflerfish or Equinox.

In order to run Weblounge, you will need the following pieces of software preinstalled on your system:

* Apache Felix 3.0 or later. [download] Alternatively, you are free to install the OSGi container of your choice.
* Java Development Kit 6.0 or later. [download]
  Make sure you are actually running the jdk and not only the runtime version (jre).
* Weblounge Quickstart 3.0 or later. [download]
This zip file contains a small number of configuration files that will get you started.

This is all that is needed in terms of required software.

## OSGi container Setup

Weblounge comes with initial support for setting up and installing Apache Felix, therefore we recommend going down that route first unless you have good knowledge about other OSGi containers. However, being truly OSGi conformant, Weblounge can be installed in any other OSGi compliant container as well.


### Copy the default configuration in place

In the unzipped weblounge quickstart directory you will find three subdirectories conf, etc and load, all of which need to be copied into your weblounge directory (overwriting the existing conf directory):

	cp -r <quickstart>/conf <weblounge.home>/
	cp -r <quickstart>/etc <weblounge.home>/
	cp -r <quickstart>/load <weblounge.home>/

	
### Add the start script

To make sure that Weblounge is started with the right set of parameters for the Java virtual machine, we recommend using the start script that can be found at `docs/felix/bin`. There is one for Windows (`start.bat`) and another one for Un\*x (`start.sh`):

	cp <quickstart>/bin/* <weblounge.home>/bin

Adjust the upper part of the script to reflect your environment, ie. the entry for `WEBLOUNGE_HOME` and `WEBLOUNGE_WORK`. Be sure to have `WEBLOUNGE_WORK` point to a directory with write access, since this is where the content repository, logs and temporary files go. A bit further down in the start script, some more fine grained configuration options are available, too.

	WEBLOUNGE_HOME="/Applications/Weblounge"
	WEBLOUNGE_WORK="/Library/Weblounge"


### Startup

You are now ready for take-off! Start Weblounge using the start script that you just prepared and watch the commandline fill with log messages telling you that the various Weblounge services are starting. Please note that the first time that you start felix, all shared OSGi bundles need to be downloaded first, so be patient! After a few seconds, you should see a prompt, where you can enter `lb` to see the installed bundles:

	weblounge> lb
	START LEVEL 6
		ID|State      |Level|Name
	    0|Active     |    0|System Bundle (3.0.4)
    	1|Active     |    6|Apache Felix Bundle Repository (1.6.2)
	
    	...

	    6|Active     |    6|Weblounge Cache (3.0.0.SNAPSHOT)
	    7|Active     |    6|Weblounge Cache API (3.0.0.SNAPSHOT)
		8|Active     |    6|Weblounge Common (3.0.0.SNAPSHOT)
	    9|Active     |    6|Weblounge Common API (3.0.0.SNAPSHOT)
	   10|Active     |    6|Weblounge Content Repository (3.0.0.SNAPSHOT)
	   11|Active     |    6|Weblounge Content Repository API (3.0.0.SNAPSHOT)
	   12|Active     |    6|Weblounge Dispatcher (3.0.0.SNAPSHOT)
	   13|Active     |    6|Weblounge Dispatcher API (3.0.0.SNAPSHOT)
	   14|Active     |    6|Weblounge Kernel (3.0.0.SNAPSHOT)
	   15|Active     |    6|Weblounge Taglibrary (3.0.0.SNAPSHOT)
	   16|Active     |    6|Weblounge Test Site (3.0.0.SNAPSHOT)
	   17|Active     |    6|Weblounge Workbench (3.0.0.SNAPSHOT)
	
		...


Make sure all of them are actually listed as either Active or Resolved.

**Congratulations, You made it!** Weblounge should now be serving requests at `http://localhost:8080`.
Type `stop 0` at the prompt or press `ctrl+c` to shut down Felix.