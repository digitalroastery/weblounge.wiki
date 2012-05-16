## Prerequisites

First of all, make sure you followed the <tt>Quickstart</tt> guide. In order to build and run Weblounge locally, you will need (in addition to what the quickstart suggests) the following pieces of software preinstalled on your system:

### Java Development Kit 6

In order to run Weblounge, you will need a [Java Development Kit 6.0](http://www.oracle.com/technetwork/java/javaee/downloads/index.html) or later. Make sure a jdk running and not only a runtime version (jre). `javac -version` will help verify this.

    $> javac -version
    javac 1.6.0_31

### Apache Maven 3

Weblounge uses [Apache Maven](http://maven.apache.org) as the build tool. Use `mvn -version` should indicate that it is installed and running properly.

    $> mvn -version
    Apache Maven 3.0.3 (r1075438; 2011-02-28 18:31:09+0100)

### Weblounge Environment variable

Both building Weblounge from source and running it requires the definition of the environment variable `WEBLOUNGE_HOME`. On Un*x systems, define the following in your shell environment:

    $> export WEBLOUNGE_HOME=<path to weblounge checkout>

This guide will assume that you are using Eclipse as your IDE, but any other development tool is fine as well. Please feel free to add setup instructions for other development environments to the FAQ section.

## Git Setup

The project's [git repository](http://github.com/entwinemedia/weblounge) is hosted at [github](http://github.com) and is open for read access to anyone, while write access is restricted to committers. Please read the document on [governance](Governance) to learn how to become a commiter on the project.

Using your favorite git client, checkout the code and either switch to the `master` or to the `develop` branch. Master contains releases only, while develop represents the current SNAPSHOT releases.

    $> git clone git@github.com:entwinemedia/weblounge.git weblounge
    $> git checkout develop

### Repository layout

### Maven Setup

The Weblounge project is using [Apache Maven](http://maven.apache.org) as its build tool and follows the proposed directory layout. Using Maven, it becomes an easy task to import the project into the development environment of your choice, to test the software or to create releases.

Maven itself is written in Java and needs some memory fine tuning in order to work properly with larger projects. Simply add a `MAVEN_OPTS` variable to your environment and export it to the shell. Using Un*x and the bash shell, this would look similar to

    export MAVEN_OPTS="-Xms256m -Xmx512m -XX:PermSize=64m -XX:MaxPermSize=128m"

### Eclipse Setup

With Eclipse being the development environment of choice for many Java developers, it comes as no surprise that there is a lot of support when it comes to integrating the IDE into a developer's daily work. This is especially true for the build tool Maven.

#### Importing projects

To setup Weblounge for development with Eclipse, navigate to `WEBLOUNGE_HOME` and issues the following command, which will create project files for Eclipse, including javadocs and source attachments for the projects and their referenced libraries:

    mvn eclipse:eclipse -DdownloadSources=true -DdownloadJavadocs=true

Next, fire up Eclipse, optionally create a new workspace and choose `File -&gt; Import...`, where you need to navigate to `weblounge.trunk` and import all of the modules.

#### Maven Eclipse Plugin

The full integration between Eclipse and Maven can be achieved by activating the [Eclipse Maven Plugin](http://maven.apache.org/eclipse-plugin.html). If you are using a recent release of Eclipse, the plugin can easily be installed by choosing `Help -&gt; Install new Software...`.

Right click on the imported projects and choose `Maven -&gt; Enable Dependency Management`. From now on, when you update code in one project, the changes will automatically be picked up by depending projects without the need to do a `mvn install` from the commandline.

#### Install coding styles and templates

In order to achieve a project-wide, consistent look of the code, which is key to a low barrier of entry for new developers, Weblounge comes with a predefined set of templates and styles for Eclipse that can easily be imported.  In the Eclipse preferences navigate to the Java `Code Style` page. In each of the sections `Code templates`, `Formatter` and `Organize imports` you will find an `Import...` button.

The configuration files for weblounge are located at `WEBLOUNGE_HOME/docs/eclipse`.

## Build Process

Thanks to its tight integration with Maven, building weblounge is as easy as calling Maven with the correct parameters and goals.

### Local build

Change to your local checkout directory (you should see the Maven build file `pom.xml`) and have Maven do the rest:

    mvn install

Typically, these builds take a fair amount of time during the first run since all of the dependencies need to be downloaded to the local maven repository. Once this is done, subsequent builds will run much faster.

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

### Deployment to the Maven server

Deploying to the project's maven repository is easy as well. Just make sure you build sources and javadocs as well, so developers can take advantage of your documentation efforts:

    mvn clean javadoc:jar source:jar deploy

### Performing a release

Switch to `develop` branch.

#### Preparing the release

    mvn release:prepare

#### Performing the release

    mvn release:perform

#### Merge the release into master

TODO