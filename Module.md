# Module

A module defines building blocks for a site. A building block can be a content element ("pagelet") that is placed on a page, a piece of code that is executed upon a request ("action"), an image style definition that produces a certain variation of an image from the content repository or code that is executed either once or on a regular schedule ("job"). Following is the full list of elements that may be defined by a module:

   * Identifier
   * Enabled status
   * Name
   * Implementation class
   * Pagelets
   * Actions
   * Jobs
   * Image styles

The module descriptor elements are part of the [http://www.entwinemedia.com/weblounge/3.0/modle](http://www.entwinemedia.com/xsd/weblounge/3.0/module.xsd) namespace.

## Identifier
The module identifier needs to meet these requirements:

   * Uniqueness: there can only be one single module with a given identifier in each site. However, different sites may have modules with the same identifier
   * Wellformedness: the identifier needs to match this regular expression: `^[a-zA-Z0-9]+[a-zA-Z0-9-_.]*$`

The regular expression makes sure that the module identifier can be used in path names and urls and basically states that it must consist of alphanumeric characters, digits, hyphens, underscores and periods only and needs to start with either an alphanumeric character or a digit, while its minimum length is 1.

    <module id="test">

**Mandatory:** yes

## Enabled state
Depending on the value of the `enabled` tag, the module is either loaded upon starting of the site or remains inactive.

    <enabled>true|false</enabled>

**Mandatory:** no <br/>
**Default:** `true`

## Implementation class

By default, sites will be using the default implementation that is provided by Weblounge. However, administrators are able to provide their own implementation or an extended version of the default site implementation. Anyway, should an implementation be provided, it needs to implement the `ch.entwine.weblounge.common.site.Module` interface.

    <class>ch.entwine.weblounge.test.site.TestModule</class>

**Mandatory:** no <br/>
**Default:** `ch.entwine.weblounge.common.impl.site.ModuleImpl`

## Name
The site name is used in the administrative user interfaces and the Weblounge shell. If it is missing from the site configuration, the site identifier is used instead.

    <name>Weblounge Test Module</name>

**Mandatory:** no <br/>
**Default:** site identifier

## Pagelets
The language section specifies the languages that are active for this site, which means that content can be added in any of these languages. At least one language needs to be provided. If multiple languages are specified, one of them should be marked `default`.

    <languages>
      <language default="true">de</language>
      <language>en</language>
    </languages>

**Mandatory:** yes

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
	
With experience in other popular CMS you may think you don't need special Modules for your Site. All you wanna do is just publishing some Pages with simple static text content.

In Weblounge although, a Site without at least one Module is more or less useless. All content building blocks, even the simplest one like a text paragraph, is provided by Modules. There are no built in Modules (core modules) provided by Weblounge itself. Every Site has to bring its own Modules.

You don't have to start from scratch anyway. The Weblounge test Site comes with some ready-to-use basic modules which you just can copy & paste over to your own Site.

## Structure

All Modules reside inside the `modules` folder in the `$site-root`. A typical structure for a Module named `demo` would look like:

	site
	  \modules
		\demo
		  \i18n
			messages.xml
			messages_en.xml
			messages_de.xml
		  \pagelets
			message.jsp
            message_editor.jsp
		  module.xml


### module.xml

A Module contains at least a module definition file (`module.xml`). A basic module.xml looks like this:

	<?xml version="1.0" encoding="UTF-8"?>
	<module id="demo" xmlns="http://www.entwinemedia.com/weblounge/3.0/module" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://www.entwinemedia.com/weblounge/3.0/module http://www.entwinemedia.com/xsd/weblounge/3.0/module.xsd">

	  <enable>true</enable>
	  <name>Demo module</name>

	  <pagelets>
    	<pagelet id="message" composeable="true">
		  <name>Shows a simple text message</name>
		  <renderer>file://${module.root}/pagelets/message.jsp</renderer>
		  <editor>file://${module.root}/pagelets/message_editor.jsp</editor>
		  <recheck>1H</recheck>
		  <valid>1d</valid>
		</pagelet>
	  </pagelets>

	  <actions>
		<action id="demoaction">
		  <name>Demo action</name>
		  <class>net.acme.weblounge.DemoAction</class>
		  <mountpoint>/demo/action</mountpoint>
		  <page>/demo</page>
		</action>
	  </actions>

	  <imagestyles>
		<imagestyle id="bigimage">
		  <name>Big image</name>
		  <scalingmode>box</scalingmode>
		  <width>800</width>
		  <height>600</height>
		</imagestyle>
	  </imagestyles>

	</module>


### i18n

The folder `i18n` is reserved for i18n files. For more information about internationalization support inside Weblounge have a look at [I18n](I18n).


### Pagelets



### Other resources