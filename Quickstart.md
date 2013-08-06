Weblounge comes bundled with Apache Felix 3, but this doesn't mean it can't be intalled in another OSGi container. The advantage of bundling Weblounge with Apache Felix is that developers and adopters will have Weblounge up and running much quicker, as there is no need to install and configure an OSGi container as part of the default setup.

Getting to a running instance of Weblounge consists of installing preliminary software (Prerequisites), setting up the environment (Environment Setup) and finally checking out and building the Weblounge codebase (Check out and Build).

## Prerequisites

### Java Development Kit 6

In order to run Weblounge, you will need a [Java Development Kit 6.0](http://www.oracle.com/technetwork/java/javaee/downloads/index.html) or later. Make sure a jdk running and not only a runtime version (jre). `javac -version` will help verify this.

    $> javac -version
    javac 1.6.0_31

### Apache Maven 3

Weblounge uses [Apache Maven](http://maven.apache.org) as the build tool. Use `mvn -version` should indicate that it is installed and running properly.

    $> mvn -version
    Apache Maven 3.0.3 (r1075438; 2011-02-28 18:31:09+0100)

## Environment Setup

### Specifying Weblounge Home

Both building Weblounge from source and running it requires the definition of the environment variable `WEBLOUNGE_HOME`. On Un*x systems, define the following in your shell environment:

    $> export WEBLOUNGE_HOME=<path to weblounge checkout>

### Setting suitable memory settings for Maven

Maven is a Java application itself and by default is running with the standard memory settings. Unfortunately, those settings are not sufficient in order to build Weblounge, which is why `MAVEN_OPTS` need to be specified that assign more memory to the Maven process:

    $> export MAVEN_OPTS="-Xms256m -Xmx512m -XX:PermSize=64m -XX:MaxPermSize=128m"

## Optional Helper Applications

### ImageMagick

Weblounge is using server side scaling of images in order to send as little data over the wire and thereby make web pages load as fast as possible. Even though a native Java implementation is present to do the job, ImageMagick is much more powerful and supports way more image formats.

    $> yum install ImageMagick

ImageMagick is available to install in many ways, including but not limited to CentOS/RHEL's yum and Mac OS X's Homebrew or MacPorts.

### PhantomJS

In order to deliver preview images of web pages, mostly used in the Weblounge editor, [PhantomJS](http://phantomjs.org) is used as a headless browser, rendering the output on the server side first to HTML and then into an image.

    $> yum install PhantomJS

For some platforms, PhantomJS is available as a packaged install. However, there are [binary downloads](http://phantomjs.org/donwload.html) for most platforms and it's manual installation is as simple as:

    $> curl -O https://phantomjs.googlecode.com/files/phantomjs-1.9.1-linux-i686.tar.bz2
    $> tar xvf phantomjs-1.9.1-linux-i686.tar.bz2
    $> mkdir -p <weblounge.home>/lib/libexec
    $> cp phantomjs-1.9.1-linux-i686/bin/phantomjs <weblounge.home>/lib/libexec/

On some platforms, the libraries freetype and fontconfig need to be installed to complete the installation.

## Checkout and Build

Using your favorite git client, checkout the code and either switch to the `master` or to the `develop` branch. Master contains releases only, while develop represents the current SNAPSHOT releases.

    $> git clone git@github.com:entwinemedia/weblounge.git weblounge
    $> git checkout master

Then build Weblounge by running Maven:

    $> mvn install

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

To make sure that Weblounge is started with the right set of parameters, it is recommend to use the start script that can be found in the `bin` directory. There is one for Windows (`start.bat`) and another one for Un*x (`start.sh`). 

    $> bin/startup.sh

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