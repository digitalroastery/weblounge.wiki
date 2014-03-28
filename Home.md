Welcome to Weblounge, the multilingual, template-based web content management system. Weblounge is designed for small to medium enterprises that are looking for a modern system that is easy to use for their staff members or clients and at the same time provides rich possibilities and a powerful architecture to support extension and integration needs.

## Specification
Weblounge is built ontop of the [OSGi](http://www.osgi.org) platform and hence ships as a well-architected package of modularized, service oriented components. It is based on [Java EE 6](http://www.oracle.com/technetwork/java/javaee/overview/index.html), which means that it will not only run on many platforms but is also type safe, written for the server side and can be deployed to most if not all container that are compliant with the [OSGi specification 4.2](http://www.osgi.org/Release4) like [Apache Felix](http://felix.apache.org), [Knopflerfish](http://www.knopflerfish.org/) or [Equinox](http://www.eclipse.org/equinox/).

Following is a brief overview over what Weblounge provides:

* Truly multilingual
* Template based, guarantees for a consistent look & feel
* Easy to use, web 2.0 user experience
* Service oriented and modular architecture
* Based on Java 2 Enterprise Edition 6.0
* Countless integration options

## Documentation
In case you just want to give Weblounge a try, both the quickstart section as well as the other guides will take you down the right path.

* [Installation Guide](wiki/Installation Guide)
* [Operations Guide](wiki/Operations Guide)
* [Configuration Guide](wiki/Configuration Guide)
* [Site Authoring](wiki/Site Authoring)
* [Developers Guide](wiki/Developers Guide)
* [Technology Stack](wiki/Technology-Stack)
* [Miscellaneous Documentation](wiki/Miscellaneous)

To become involved as a developer, the documents around development setup and practices, project communication and governance might be good starting points.

* [Developer Setup](wiki/Developer-Setup)
* [Development Practices](wiki/Development-Practices)
* [Communication](wiki/Communication)
* [Governance](wiki/Governance)

## Roadmap
After having pushed **Weblounge 3.1** out the door in October 2012, with a couple of minor releases following, further progress on the project may be tracked by looking at the commit messages and [tickets](issues). Visit the [roadmap](wiki/Roadmap) document to find a list of goals for the upcoming 3.2 release, scheduled at the beginning of 2013.

## Source
The latest release of Weblounge (currently 3.1.7) can be found on the `master` branch of the [git repository](http://github.com/entwinemedia/weblounge), whereas the latest, cutting edge version will be available on the `develop` branch.

## Download
A binary release of the latest version is available for [download](http://downloads.entwinemedia.com/weblounge/weblounge-3.1.7.zip) as a zipped archive and ready to be launched.

## Maven
Maven artifacts of both [release](http://maven.entwinemedia.com/content/repositories/releases/) and [snapshot](http://maven.entwinemedia.com/content/repositories/snapshots/) versions are available from Entwine's [Maven repository](http://maven.entwinemedia.com).

    <repository>
      <id>entwine.releases</id>
      <url>http://maven.entwinemedia.com/content/repositories/releases</url>
    </repository>

    <repository>
      <id>entwine.snapshots</id>
      <url>http://maven.entwinemedia.com/content/repositories/snapshots</url>
    </repository>

## License
Weblounge is licensed under the [GNU Library General Public License](http://www.gnu.org/licenses/old-licenses/lgpl-2.0.html).

**Free as in...**

This means that you can look at the code, add missing functionality or correct any bugs that might have made it past QA. The only thing that the license asks for is that you contribute back the changes and improvements that you made to the codebase. Without any doubt will you be able to profit from others doing so as well. Think twice before building your business ontop of free and open software and at the same time keeping added value to yourself: it will result in your own code base becoming either unmaintained or forked, none of which will be of any value to you.