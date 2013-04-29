# Operations Guide

## Starting and Stopping
Weblounge can be started in two modes: interactive and service mode. Interactive mode is tied to a login shell and offers commandline access to the [Felix OSGi shell](http://felix.apache.org/site/apache-felix-gogo.html).
Interactive usage is usually preferred in development environments, while service mode is used to run Weblounge as a service.

### Interactive Mode
In order to start Weblounge in interactive mode, change directory to the Weblounge home directory, then issue

	bin/start.sh

To shutdown Weblounge, either type

	weblounge> stop 0

or simply use `ctrl^c.

### Service Mode
Starting and stopping Weblounge as a service is obviously dependent on the operating system it is installed in. Referring to the guide describing the [Advanced Linux Installation](Advanced Linux Installation), the service can be started using

	service weblounge start

and stopped using

	service weblounge stop

accordingly.

## Management Console

To facilitate system operators in managing a Weblounge installation, extensions are being provided to the default OSGi shell. The \[weblounge shell](Weblounge Shell) document describes which commands are being supported and how to use them.

#### Apache Felix Web Console
In non-interactive environments, the OSGi shell may not be available. Instead, the [Apache Felix Web Console], reachable at `/system/console` on the Weblounge installation, will reveal all the status information available. Note that only Weblounge users with role "System Administrator" have access to that console.

\[\[images/felix-web-console.png]]

In the console, state information can be obtained on the bundle and component level. At the same time, configuration values can be inspected and changed at runtime, and last but not least, the console shows information on the health and status of the Java Virtual Machine that is running Weblounge.

## Logging

Weblounge uses [Pax Logging], which is a logging framework that is bundling a number of log implementations for the OSGi environment. [Log4j] is used to define where log files are being located and what to log, defined in all details at `/etc/services/org.ops4j.pax.logging.properties`.

Following is a very brief introduction to the Log4j setup as used in Weblounge. Please move over to the [Log4j documentation] to learn how to get the most out of that logging framework.

#### org.ops4j.pax.logging.properties
First, the default log level is defined to be `WARN` and it is declared that the framework is supposed to be logging to two different log channels, stdout (the console) and to a file.

    log4j.rootLogger=WARN,stdout,file

Next, logging to the console is defined in terms of layout (how are the log messages formatted?). The Log4j documentation has all the bells and whistles documented ready for you to use. In Weblounge, we are simply logging the time stamp, the log level, along with the class name and the line of code that is issuing the log statement.

    # Console logging
    log4j.appender.stdout=org.apache.log4j.ConsoleAppender
    log4j.appender.stdout.layout=org.apache.log4j.PatternLayout
    log4j.appender.stdout.layout.ConversionPattern=%d{HH:mm:ss} %5p (%C{1}:%L) %m%n

The same is true in terms of log layout for the file. The additional configuration tells the logging framework to use rotating log files and put them into `${weblounge.logdir}`, an environment variable that needs to be specified in the start script using `-Dweblounge.logdir=<path to the log directory>`.

    # File
    log4j.appender.file=org.apache.log4j.RollingFileAppender
    log4j.appender.file.layout=org.apache.log4j.PatternLayout
    log4j.appender.file.layout.ConversionPattern=%d{yyyy-MM-dd HH:mm:ss} %5p (%C{1}:%L) %m%n
    log4j.appender.file.maxFileSize=10MB
    log4j.appender.file.maxBackupIndex=4
    log4j.appender.file.File=${weblounge.logdir}/weblounge.log
 
Specific Java packages and classes can be set to log levels different from the default one as defined at the top of the file. Like this, debugging and monitoring of certain pieces of functionality can easily be achieved. In this setup, everything that is logged inside the `ch.entwine.weblounge` package (or nested therein) is logged at levee `INFO`, where log statements from the package `org.apache.cxf` are ignored unless their level is `ERROR` or above.

    # Weblounge
    log4j.logger.ch.entwine.weblounge=INFO
    
    # CXF warnings are not interesting
    log4j.logger.org.apache.cxf=ERROR

## Monitoring
There are various levels of monitoring a web application such as Weblounge, starting from simple up/down monitoring to very detailed function monitoring.

### Service up/down monitoring
Weblounge supports service status monitoring through the `/weblounge-health` url. The return code will be one out of:
* `200 (OK)`: Weblounge is up and running and all installed sites are marked as `online`.
* `409 (CONFLICT)`: Weblounge is up and running but one or more of the installed site is not online.

### Function monitoring
Detailed monitoring of individual pieces of functionality within Weblounge should be performed using Weblounge's [REST endpoints].

## Directories
### Data directories
Weblounge contains three directories that are relevant, if not critical, to proper operations. The one critical directory contains the working file repository, the other two are housing the search index and the work data.

#### Content repository
The content repository is the place where pages, images, files and movies are stored in their original form. The content repository can come in different implementations, some of which store their data on remote systems such as [Amazon's S3].

Following the setup instructions, the directory containing the repository while using the file system content repository implementation is `sites-data`, either located in the `weblounge.home` directory or in `/var/lib/weblounge`. In production set-ups, it makes sense to include this directory in a regular and potentially versioned backup.

Configuration of the content repository can happen in multiple location. First of all, there is a system wide default on which content repository implementation to use if a site does not specify a preference of its own. For the filesystem content repository, the location of the data directory is defined in `/etc/services/ch.entwine.weblounge.contentrepository.filesystem.properties`.

*Location:* `/sites-data`

#### Index
Weblounge keeps its search indices, which are implemented using [Elasticsearch], in the `index` directory, either located in the `weblounge.home` directory or in `/var/lib/weblounge`. The indices can easily be recreated by simply stopping Weblounge, removing the contents from `index` and restarting. Keep in mind though that a reindex operation can take some time depending on the site and that the site itself will be offline during the course of the operation.

The configuration for Elasticsearch, and especially the index data location, can be found in `/etc/index/settings.yml`.

*Location:* `/index`

### Work directories
The work directory contains mostly volatile data that will be recreated as soon as the system is restarted. However, some of that data such as the image cache will take some time to be regenerated. Following is a breakdown of the work directory's subfolders. The directory's location is in `weblounge.home/work` or in `/var/tmp/weblounge`, depending on the setup.

The location of the work directory is defined in the Weblounge start script by properly setting the well-known system property `java.io.tmpdir`, while subsequent directories are located by using that system variable and appending their subdirectory names.

#### Apache Felix bundle cache
This is where the OSGi container [Apache Felix] stores its [bundle cache]. That cache stores runtime information of each bundle, such as the dependency resolution, service configuration values etc. 

The directory may not be removed at runtime, and removing it as part of a restart will simply restore all bundles to their original state and trigger dependency resolution. Sometimes, Apache Felix gets confused about bundle states, especially in case of updates to an installed bundle, and in most cases it is helpful to clear the bundle cache and restart.

*Location:* `/work/felix`

#### JSP compiler
The embedded [Jasper JSP compiler] is used to create Java classes out of Java Server Page files (JSPs). Those JSPs are used for rendering in Weblounge and are a central technology to the creation of page templates and pagelets. Whenever Jasper encounters a request to a JSP, it will parse the JSP and compile it into a Java class, which it will then execute in order to create output that is served back to the client.

Removing that directory at any time will trigger recompilation of the Java Server Pages into Java classes. Note that during startup of every site, a process called "Precompiler" is started, that will simulate a request to each Java Server Page contained in the site's bundle to force compilation of those JSPs. This is done in order to have the compiled code ready when requests start coming in.

*Location:* `/work/jasper`

#### Cache serialization
With every site, there is a cache service, and with that comes a serialization path of that cache to disk. When configured, the cache uses this path to store cached contents between restarts, so that the cache has already been warmed when requests start coming in.

This file should not be removed at runtime, and will result in an empty cache when removed at system startup time.

*Location:* `/work/sites/<site>/cache`

#### Image cache
Weblounge knows about a concept called [image styles], which allows site authors to reference variations of an image that is stored in the content repository, such as a scaled down or cropped derivative. In the image cache, Weblounge is storing those derivatives so that the calculations needed to create them only need to be made once.

The relevant parts of the image cache is automatically deleted if Weblounge detects that an image style definition has changed, to make sure that the updated style is being applied to all images. In addition, the image styles may be deleted at any given time and will be recreated by Weblounge. Keep in mind though that recreation may use some time and resources, as image calculations usually are cpu intensive.

*Location:* `/work/sites/<site>/images`