# Content Repository Configuration
## Default content repository
By default, weblounge will load the site content from the bundle that contained the site (i. e. it is using the `BundleContentRepository` in its out of the box configuration). This behavior can be changed in the configuration at `/etc/services/ch.entwine.weblounge.contentrepository.factory.properties`. In addition, individual sites can overwrite the default setting and define their own content repository implementation.

### Content Repository Types
	contentrepository.type=ch.entwine.weblounge.contentrepository.impl.fs.FileSystemContentRepository

The following types are available:

#### Bundle Content Repository
The class `ch.entwine.weblounge.contentrepository.impl.bundle.BundleContentRepository` implements a repository which will load the content from the `repository` directory of the site's bundle. The repository does not accept any changes and will appear as a `ContentRepository` object to Weblounge services.

A typcial example for sites using bundle content repositories may be documentation sites or product catalogs that are running off a read-only disk.

#### Writable Bundle Content Repository
Content repositories of type `ch.entwine.weblounge.contentrepository.impl.bundle.WritableBundleContentRepository` behave much like the `BundleContentRepository`. However, as the name suggests, the repository will be writable, and its contents are loaded from the site's bundle and written to the `SITES_DATA` directory.

Writable bundle content repositories are great for sites that come with an initial set of content that then needs to be edited. The test site which comes with Weblounge is using this content repository implementation.

#### File System Content Repository
This content repository of type `ch.entwine.weblounge.contentrepository.impl.file.FileSystemContentRepository` is writable and its contents are located in the directory identified by the `SITES_DATA` setting that is passed to the Java Virtual Machine on startup.


## Bundle Content Repository
If the bundle or writable bundle content repository has been chosen as the default content repository implementation, then additional keys can be configured in `/etc/services/ch.entwine.weblounge.contentrepository.bundle.properties`.

You are free to use any of the standard java properties such as ${user.home} or any environment parameter that was passed to the vm as in `-Dweblounge.home=/usr/share/weblounge`

### Root directory location
Directory where the repository root is located.

Each site will get it's own subdirectory within this directory named after the site identifier. The idea is to provide ${weblounge.sitesdatadir} at startup time (by specifying `-Dweblounge.sitesdatadir=/path/to/sitesdata`), so there should be no need to modify this parameter. When commented out, the default value is `${weblounge.sitesdatadir}`.

	contentrepository.bundle.root=${weblounge.sitesdatadir}

### Repository Cleanup
Remove temporarily created repository indices on disconnect. They will be recreated at start time, which will take a few moments depending on the size of your site. [yes|no|true|false|on|off]

	contentrepository.bundle.cleanup=no

## File System Content Repository
If the filesystem content repository has been chosen as the default content repository implementation, then additional keys can be configured in `/etc/services/ch.entwine.weblounge.contentrepository.filesystem.properties`.
### Root directory location
Directory where the repository root is located. Each site will get it's own subdirectory within this directory named after the site identifier. The idea is to provide ${weblounge.sitesdatadir} at startup time (by specifying -Dweblounge.sitesdatadir=/path/to/sitesdata), so there should be no need to modify this parameter. When commented out, the default value is [${java.io.tmpdir}/sites-data].

	contentrepository.fs.root=${weblounge.sitesdatadir}

## Site specific content repositories
In addition to the default content repository, a site may specify it's implementation, thus overwriting the default value. To do this, the site needs to be registered in the OSGi environment with the property `contentrepository.type` set to the full class name of the repository implementation.

The default approach to registering sites is to configure a `SiteActivator` using declarative services (DS). Therefore, to register a special implementation of the content repository, it is sufficient to add a `property` element to the component declaration:

	<?xml version="1.0" encoding="UTF-8"?>
	    <scr:component xmlns:scr="http://www.osgi.org/xmlns/scr/v1.1.0" activate="activate" deactivate="deactivate" immediate="true" name="Weblounge Test Site">
  	    <implementation class="ch.entwine.weblounge.common.impl.site.SiteActivator" />
  	    <property name="service.description" value="Weblounge Test Site" />
  	    <property name="contentrepository.type" value="ch.entwine.weblounge.contentrepository.impl.bundle.BundleContentRepository" />
	</scr:component>

Deploying this bundle will result in the site using a `BundleContentRepository`.

Note that you may specify any of the properties used in the default content repository configuration to overwrite the default settings for this site.