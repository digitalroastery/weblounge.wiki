# Site descriptor

A site is a domain that is deployed within a Weblounge instance. It is associated with one or more urls and contains all pieces of information that define a site, namely

   * Identifier
   * Name
   * Implementation class
   * Startup behavior
   * Urls
   * Administrator
   * Language
   * Page templates
   * Page layouts
   * Site options

as well as a set of [modules](Module) that add functionality in terms of actions, jobs, composeables and image styles. The site descriptor elements are part of the [http://www.entwinemedia.com/weblounge/3.0/site](http://www.entwinemedia.com/xsd/weblounge/3.0/site.xsd) namespace.

## Identifier
The site identifier is used in numerous places throughout the Weblounge ecosystem, therefore it needs to meet these requirements:

   * Uniqueness: there can only be one single site with a given identifier
   * Wellformedness: the identifier needs to match this regular expression: `^[a-zA-Z0-9]+[a-zA-Z0-9-_.]*$`

The regular expression makes sure that the site identifier can be used in path names and urls and basically states that it must consist of alphanumeric characters, digits, hyphens, underscores and periods only and needs to start with either an alphanumeric character or a digit, while its minimum length is 1.

    <site id="weblounge-test">

**Mandatory:** yes

## Startup behavior
Depending on the value of the `autostart` tag, the site is either automatically started as soon as it appears within Weblounge or needs to be activated using either the administration tools or the [Weblounge shell](Weblounge Shell).

    <autostart>true|false</autostart>

**Mandatory:** no <br/>
**Default:** `true`

## Implementation class

By default, sites will be using the default implementation that is provided by Weblounge. However, administrators are able to provide their own implementation or an extended version of the default site implementation. Anyway, should an implementation be provided, it needs to implement the `ch.entwine.weblounge.common.site.Site` interface.

    <class>ch.entwine.weblounge.test.site.TestSite</class>

**Mandatory:** no <br/>
**Default:** `ch.entwine.weblounge.common.impl.site.SiteImpl`

## Name
The site name is used in the administrative user interfaces and the Weblounge shell. If it is missing from the site configuration, the site identifier is used instead.

    <name>Weblounge Test Site</name>

**Mandatory:** no <br/>
**Default:** site identifier

## Languages
The language section specifies the languages that are active for this site, which means that content can be added in any of these languages. At least one language needs to be provided. If multiple languages are specified, one of them should be marked `default`.

    <languages>
      <language default="true">de</language>
      <language>en</language>
    </languages>

**Mandatory:** yes

## Domains
One or more domains can be served by one site. The urls need to comply with the URL specification [ RFC 2396](http://www.ietf.org/rfc/rfc2396.txt). If the scheme (protocol) or the port is missing, then every protocol (http, https) and every port number will match. 

#### Environment
Weblounge supports the notion of *environment*s, which allows implementation of differing behavior depending on the environment a site is running in. Possible values for the environment are:

* production
* staging
* development

Urls are one of site's properties that is likely to change (think staging server, production server), therefore the domain definition takes the corresponding environment as a parameter. There can be multiple urls for the same kind of environment and one of them can be declared the default.

    <domains>
      <url>localhost</url>
      <url environment="staging">blog-test.entwinemedia.com</url>
      <url environment="staging" default="true">blog-staging.entwinemedia.com</url>
      <url environment="production">blog.entwinemedia.com</url>
    </domains>

**Mandatory:** yes

## Site administrator
The site administrator is the one login to the site that is always active, unless no password is set. All of the notifications are sent to his e-mail address if specified. Except for the login, which needs to conform to the the regular expression `^[a-zA-Z0-9]+[a-zA-Z0-9-_.]*$`, all fields are optional.

    
	<security>
	  <administrator>
	    <login>testadmin</login>
	    <password type="plain">secret</password>
	    <name>Web Office</name>
	    <email>weboffice@nowhere.com</email>
	    <language>en</language>
	    <properties>
	      <property>
	        <name>key</name>
	        <value>value</value>
	      </property>
	    </properties>
	  </administrator>
	</security>


Instead of specifying the &lt;name/&gt;, a combination of &lt;firstname/&gt;, &lt;lastname/&gt; is valid as well.

The &lt;language/&gt; field is used to determine the language for notifications that are sent to the administrator.

The properties section can take any number of properties, but is unused as of today.

**Mandatory:** yes

## Page templates

Page templates define the set of templates that are available to site editors. Except for the id which needs to conform to the the regular expression `^[a-zA-Z0-9]+[a-zA-Z0-9-_.]*$` and the renderer, all fields are optional.

	<templates>
	  <template id="blog" composeable="true" default="true">
	    <renderer>${site.root}/templates/template.jsp</renderer>
	    <stage>main</stage>
	    <recheck>1d10M</recheck>
	    <valid>1w1d1H1M</valid>
	    <name>Default template</name>
	  </template>
	</templates>

When a template is marked as being `composeable`, it will show up in the editors user interface and can be selected as the template for a new page (default). Switching this value to `false` will hide it, but still make it available to other parts of the system, such as [actions](Action) or [jobs](Job).

#### Path to the template
The `<renderer>` can either be specified as full urls or relative to the site root directory and may use variables that have been defined on the commandline using the `-D<parameter>=<value>` construct. To make defining templates easy for site authors, Weblounge knows about this special variable:

* `site.root`: the site's root directory

which Weblounge will convert to the correct url at runtime.

#### Stage
The tag `<stage>` defines the main editing area (composer) on this page and is used for [HTML action](HTML Action) implementations that do not specify a content area to place its output into but decide to go with the respective template's default rendering area.

#### Cache directives
The two durations `<recheck>` and `<valid>` support Weblounge in telling the client when to check back for new or updated content created using this template (used in `Cache-Control` and `Expires` HTTP response headers) and when to invalidate such content from the internal caching system to enforce rendering. It is possible to either put in long values indicating milliseconds or, alternatively, following the syntax `xmywzduHvM`, where, x, y, z, u and v indicate

* `x` months
* `y` weeks
* `z` days
* `u` hours
* `v` minutes.
Note that that both recheck and valid times may be further decreased (shortened) by elements that are placed on a page using this template.

**Mandatory:** no

# Sample
The test site that comes with Weblounge contains a site descriptor that may be used as a starting point for new sites:

	<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
	<site id="weblounge-test" 
		xmlns="http://www.entwinemedia.com/weblounge/3.0/site"
		xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" 
		xsi:schemaLocation="http://www.entwinemedia.com/weblounge/3.0/site http://www.entwinemedia.com/xsd/weblounge/3.0/site.xsd">
		
	  <autostart>true</autostart>
	  
	  <class>ch.entwine.weblounge.test.site.TestSite</class>
	  
	  <name>Weblounge Test Site</name>
	  
	  <languages>
	    <language default="true">de</language>
	    <language>fr</language>
	    <language>en</language>
	  </languages>
	
	  <!-- have the site listen to localhost, 127.0.0.1 and test in all three environments -->
	  <domains>
	    <url environment="production" default="true">http://test:8080</url>
	    <url environment="production">http://localhost:8080</url>
	    <url environment="production">http://127.0.0.1:8080</url>
	    <url environment="staging" default="true">http://127.0.0.1:8080</url>
	    <url environment="staging">http://localhost:8080</url>
	    <url environment="staging">http://test:8080</url>
	    <url environment="development" default="true">http://localhost:8080</url>
	    <url environment="development">http://127.0.0.1:8080</url>
	    <url environment="development">http://test:8080</url>
	  </domains>
	
	  <security>
	    <administrator>
	      <login>testadmin</login>
	      <password type="plain">secret</password>
	      <name>Web Office</name>
	      <email>weboffice@nowhere.com</email>
	    </administrator>
	  </security>
	
	  <templates>
	    <template id="default" composeable="true" default="true">
	      <name>Default template</name>
	      <renderer>file://${site.root}/templates/default.jsp</renderer>
	      <stage>main</stage>
	      <recheck>1d10M</recheck>
	      <valid>1w1d1H1M</valid>
	    </template>
	    <template id="alternate" composeable="true">
	      <name>Default template</name>
	      <renderer>file://${site.root}/templates/alternate.jsp</renderer>
	      <stage>main</stage>
	    </template>
	    <template id="ghost" composeable="false">
	      <name>Ghost template</name>
	      <renderer>file://${site.root}/templates/ghost.jsp</renderer>
	      <stage>main</stage>
	    </template>
	    <template id="welcome" composeable="false">
	      <name>Welcome page</name>
	      <renderer>file://${site.root}/templates/welcome.jsp</renderer>
	      <stage>main</stage>
	      <recheck>1d10M</recheck>
	      <valid>1w1d1H1M</valid>
	    </template>
	    <template id="search" composeable="false">
	      <name>Search template</name>
	      <renderer>file://${site.root}/templates/search.jsp</renderer>
	      <stage>main</stage>
	      <recheck>10M</recheck>
	      <valid>1H</valid>
	    </template>
	  </templates>
	
	  <options>
	    <!-- the site is loading its contents from the bundle itself, backed by a dedicated content repository implementation -->
	    <option>
	      <name>contentrepository.type</name>
	      <value>ch.entwine.weblounge.contentrepository.impl.bundle.WritableBundleContentRepository</value>
	    </option>
	  </options>
	
	</site>
	