# File System Layout Considerations

While Weblounge mostly consists of Java archives (jar files) and configuration files, there are a few directories that Weblounge needs to have write access to. For security reasons, systems engineers usually move as much to read only filesystems as possible in order to prevent manipulation of code and configuration.

This document details how a production setup of Weblounge could look like on RedHat Enterprise Linux 6 (RHEL 6). Most of the layout and even scripts can easily be moved or ported to other operating systems.

## User and Group
By default, Weblounge does not need to share any data or directory contents with other applications or services. Therefore, it can have its own user and group.

First, the `weblounge` group is created:

	$> group add weblounge
	
Then the user `weblounge` is added. Make sure that the user has no password set and a login shell of `/sbin/nologin` in order to prevent anyone from logging into the system with this login.

	$> useradd -g weblounge -d /usr/share/weblounge -s /sbin/nologin weblounge

## <a id="directorylayout"></a>Directory layout
### /usr/share/weblounge

This is the weblounge user's home directory and contains the read-only files and directories as well as symbolic links to the other relevant directories. Both the `bin` and `lib` directory contain what can be found in the weblounge home directory after following the [Quickstart Guide](Quickstart).

	

	$> ls -l /usr/share/weblounge
	drwxr-xr-x. root root  bin
	lrwxrwxrwx. root root  cache -> /var/cache/weblounge
	lrwxrwxrwx. root root  etc -> /etc/weblounge
	drwxr-xr-x. root root  lib
	lrwxrwxrwx. root root  sites -> /var/lib/weblounge/sites
	lrwxrwxrwx. root root  sites-data -> /var/lib/weblounge/sites-data
	lrwxrwxrwx. root root  work -> /var/tmp/weblounge

### /var/lib/weblounge
This is the data directory of Weblounge, obviously containing sites (in the form of Java Archives) and their data (xml files and the repository content such as images and other files). This is also the directory that should frequently be backed up.

	$> ls -l /var/lib/weblounge
	drwxr-xr-x. weblo weblo  sites
	drwxr-xr-x. weblo weblo  sites-data
	
### /var/cache/weblounge
The cache directory contains the Java archives that have been loaded by the OSGi container Apache Felix as well as information on service dependency resolution, also known as the [bundle cache](http://felix.apache.org/site/apache-felix-framework-bundle-cache.html). Some OSGi services use it to store runtime configuration data. Nevertheless, this directory can be cleared any time, just make sure Weblounge is *not* running.

/var/cache/weblounge needs write access by the `weblounge` user and groups and usually contains the `bundle-cache` only.

	



	$> ls -l /var/cache/weblounge
	drwxrwxr-x. weblo weblo  bundle-cache
	
### /etc/weblounge
This directory contains configuration for Weblounge itself as well as the OSGi runtime and services that it uses.


	$> ls -l /etc/weblounge
	-rw-r--r--. root root  config.properties
	drwxr-xr-x. root root  factories
	-rw-r--r--. root root  gosh_profile
	drwxr-xr-x. root root  load
	-rw-r--r--. root root  motd
	drwxr-xr-x. root root  services
	-rw-r--r--. root root  system.properties
	-rw-r--r--. root root  weblounge.conf


#### config.properties
The file `config.properties` specifies runtime options for Felix and OSGi services such as the http port.

#### factories and services
Both `factories` and `services` contain configuration files for those services of Weblounge that allow for configuration. Most notably, the admin password can be set in `ch.entwine.weblounge.systemdirectory.properties` and the type of deployment in `ch.entwine.weblounge.environment.properties`.

#### gosh_profile
When Felix is started in interactive mode, [Gogo](http://felix.apache.org/site/apache-felix-gogo.html) is the shell that is being used to allow the system administrator to operate Felix with `gosh_profile` being the place to configure it. In most deployments, there will be no need to change any of the values found in this file.


#### load
The `load` directory is used by the [Apache Felix File Install](http://felix.apache.org/site/apache-felix-file-install.html) services to indicate directories that should be watched for Java Archives to load into the OSGi container. By default, this is only the directory containing the sites at `/var/lib/weblounge/sites`.

#### weblounge.conf
This is the default configuration file when Weblounge is started as a service. It is read by the init script and can be overwritten by `/etc/sysconfig/weblounge`. Take a look at the [Service Configuration](#sysconfig) section to learn about its contents.

#### motd
Known from Linux systems, motd is used to specify a welcome message for the [Gogo Shell](http://felix.apache.org/site/apache-felix-gogo.html).

#### system.properties
The file `system.properties` specifies the startup behavior of the Apache Felix OSGi container and will in most cases remain unchanged. It defines the initial startup level and the bundles that need to be loaded at each level.

### /var/tmp/weblounge
The temp directory contains temporary data and can therefore be cleared at any time as long as Weblounge is not running. The directory is specified at startup time to be `java.io.tmpdir`, which essentially means that any temporary file created by the Java Virtual Machine will live here, unless explicitly stated otherwise.

	$> ls -l /var/tmp/weblounge
	drwxrwxr-x. weblo weblo  fileinstall-3022357472478424156
	drwxrwxr-x. weblo weblo  fileinstall--68972589641954550
	...
	drwxrwxr-x. weblo weblo  jasper
	drwxrwxr-x. weblo weblo  sites

One thing to keep in mind is that scaled images and page previews are stored here as well, located under `./sites/<site id>/images`. Removing them is fine, however there will be a one-time performance hit on every page that contains one of the images until they are being recreated.

The same is true for precompiled Java Server Pages, which are stored in the `./jasper` directory. They may be removed but will need to be recompiled once the system is started.

### /var/log/weblounge

This is the location for the log files, both showing output from the Weblounge [init script](initscript) as well as continuous log output from the different Weblounge services. The log files will be rotated on a daily basis. Logging options such as the location of log files, log file rotation and the log levels can be configured at `/etc/weblounge/services/org.ops4j.pax.logging.properties`.

## <a id="startscript"></a>Start script
Even though Weblounge comes with a Bash script that can be used to start Weblounge, it is recommended to create one that supports both the more advanced and flexible directory layout described in section [Directory Layout](#directorylayout) as well as a non-interactive execution as a service. It is in charge of putting all the startup variables found in `etc/weblounge/weblounge.conf` or `/etc/sysconfig/weblounge` respectively, together and compiling them into a command line that is then passed to the Java Runtime.

The complete script can be found [here](usr-sbin-weblounge).

## <a id="initscript"></a>Init script
A Linux service needs a script to take advantage of automated service startup using `chkconfig`. This [sample script](etc-init.d-weblounge) is starting Weblounge by using the [start script](#startscript)  at `/usr/sbin/weblounge` described above and taking into account configuration at `/etc/weblounge/weblounge.conf` and `/etc/sysconfig/weblounge`.

## <a id="sysconfig"></a>Service Configuration
The service configuration is read by the init script and provides startup configuration values for Weblounge such as directories, memory settings and the like. 

Below is a breakdown into the individual options. Note that if you followed the instructions on the directory layout, the default configuration should work just fine. The complete configuration can be found [here](etc-sysconfig-weblounge).

#### User and Group
The following settings specify the user and group that Weblounge will run as. Make sure to adjust ownerships of the [relevant directories](#directorylayout) accordingly.
	# What user should run Weblounge
	WEBLOUNGE_USER="weblounge"

	# What user should run Weblounge
	WEBLOUNGE_GROUP="weblounge"

#### Directories
This section defines the location of the directories as described [above](#directorylayout). If you have been following the instructions on the directory layout, there will be no need to change anything.

	# Where Weblounge is located
	WEBLOUNGE_HOME="/usr/share/weblounge"

	# Configuration files for Weblounge
	WEBLOUNGE_CONF_DIR="/etc/weblounge"

	# Define the Weblounge applications configuration directory
	WEBLOUNGE_CONF_EXT_DIR="$WEBLOUNGE_CONF_DIR/apps"

	# Directory for the Weblounge jars.
	WEBLOUNGE_LIB_DIR="$WEBLOUNGE_HOME/lib"

	# Work directory
	WEBLOUNGE_DATA_DIR=/var/weblounge

	# Weblounge temporary files go here
	WEBLOUNGE_TEMP_DIR="/var/tmp/weblounge"

	# Weblounge cache files go here
	WEBLOUNGE_CACHE_DIR="/var/cache/weblounge"

	# Where to put Weblounge's log files
	WEBLOUNGE_LOG_DIR="/var/log/weblounge"

	# Runtime options for Weblounge (provided as -D<option>=<value>)
	WEBLOUNGE_OPTS="-Dweblounge.home=$WEBLOUNGE_HOME"

	# Directory for Weblounge files.
	WEBLOUNGE_DATA_DIR=/var/lib/weblounge

	# Directory for the site bundles.
	WEBLOUNGE_SITES_DIR="$WEBLOUNGE_DATA_DIR/sites"

	# Directory where the data for the sites resides.
	WEBLOUNGE_SITESDATA_DIR="$WEBLOUNGE_DATA_DIR/sites-data"

#### Java Memory Settings
Depending on how many sites you run and how large those are, more or less memory will be needed. Weblounge will be running fine with a maximum heap size of 1024 MB and a permanent generation space of 256 MB.

	# JVM Memory configuration parameter
	JVM_MEMORY_OPTS="-Xmx4096m -XX:MaxPermSize=256m"

#### Debugging
In order to see what is happening in Weblounge and Weblounge sites, Java allows to attach a debugger. Below are default settings which may need to change depending on debugging requirements. In production environment, this line should be commented out.

	# Options to pass to the JVM to enable debugging
	JVM_DEBUG_OPTS="-Xdebug -ea:ch -Xrunjdwp:transport=dt_socket,address=8000,server=y,suspend=n"

#### Headless Settings
For image scaling and preview generation, the Java Virtual Machine needs access to a frame buffer, which is usually not available on server machines. The `java.awt.headless` option instructs the JVM to try and work without such a frame buffer.

	# Options for the advanced windowing toolkit
	JVM_AWT_OPTS="-Djava.awt.headless=true"

#### Encoding

The platform encoding usually does not need to change and in most circumstances is perfect when set to `utf-8`.

	# Set the vm encoding
	JVM_ENCODING_OPTS="-Dfile.encoding=utf-8"

#### Monitoring
The Java Virtual Machine provides the [Java Management Extension](http://www.oracle.com/technetwork/java/javase/tech/javamanagement-140525.html) that provides runtime information on key statistics of the Java Runtime itself as well as application metrics. The settings below may need to be adjusted to reflect the required port as well as authentication settings.

	# Options for remote monitoring
	JVM_MONITORING_OPTS="-Dcom.sun.management.jmxremote.port=9001 -Dcom.sun.management.jmxremote.authenticate=false -Dcom.sun.management.jmxremote.ssl=false"
