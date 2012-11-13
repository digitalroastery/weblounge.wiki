# Module descriptor

A module defines building blocks for a site. A building block can be a content element ("pagelet") that is placed on a page, a piece of code that is executed upon a request ("action"), an image style definition that produces a certain variation of an image from the content repository or code that is executed either once or on a regular schedule ("job"). Following is the full list of elements that may be defined by a module:

   * Identifier
   * Enabled status
   * Name
   * Implementation class
   * Pagelets
   * Actions
   * Jobs
   * Image styles

The module descriptor elements are part of the [http://www.entwinemedia.com/weblounge/3.0/module](http://www.entwinemedia.com/xsd/weblounge/3.0/module.xsd) namespace.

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
Pagelets are elements of contents such as paragraphs or images that may be placed on a page using the Weblounge editor. An editor usually has a renderer, an editor and settings related to the cache. 

See the [section on Pagelets](Pagelet) to learn more about designing content elments for your site.

	<pagelets>
	  <pagelet id="message" composeable="true">
	    <name>Shows a simple text message</name>
	    <renderer>file://${module.root}/pagelets/message.jsp</renderer>
	    <editor>file://${module.root}/pagelets/message_editor.jsp</editor>
	    <recheck>1H</recheck>
	    <valid>1d</valid>
	    <includes>
	      <link href="file://${module.root}/css/greeting.css" rel="stylesheet" type="text/css" />
	      <script src="file://${module.root}/scripts/greeting.js" type="text/javascript" />
	    </includes>
	  </pagelet>
	</pagelets>

#### Paths
The paths to both the renderer and the editor as well as to pagelet includes may be indicated using variables that have been defined on the commandline using the `-D<parameter>=<value>` construct. To make defining renderers easy for site authors, Weblounge knows about two special variables:

* `module.root`: the module's root directory inside the site
* `site.root`: the site's root directory

#### Cache directives
The two durations `<recheck>` and `<valid>` support Weblounge in telling the client when to check back for new or updated content (used in `Cache-Control` and `Expires` HTTP response headers) created using this action and when to invalidate such content from the internal caching system to force rendering. It is possible to either put in long values indicating milliseconds or, alternatively, following the syntax `xmywzduHvM`, where, x, y, z, u and v indicate

* `x` months
* `y` weeks
* `z` days
* `u` hours
* `v` minutes.

Note that that both recheck and valud times may be further decreased (shortened) by the checkeck and valid times of the template used to render this action, the page's template that the action is being rendered on or by elements that are placed on that page.

**Mandatory:** no

## Actions
An action is a piece of code that can be executed to generate a reponse for the client. Actions can be considered an equivalent to the well-known Servlet but offer support for and deep integration with the Weblounge rendering engine. The action definition itself is about mapping Java classes that are implementing the `ch.entwine.weblounge.site.Action` interface to a mountpoint within the site, as well as directories indicated towards caching.

See the [section on actions](Action) to learn more about how to use code as part of your site to generated sophisticated client responses.

	<actions>
	  <action id="demoaction">
	    <name>Demo action</name>
	    <class>ch.entwine.weblounge.test.site.DemoAction</class>
	    <mountpoint>/demo/action</mountpoint>
	    <page>/demo</page>
	    <template>/demo</template>
	    <recheck>1H</recheck>
	    <valid>1d</valid>
	    <includes>
	      <script src="file://${module.root}/scripts/greeting.js" type="text/javascript" />
	    </includes>
	  </action>
	</actions>

#### Paths
The paths to action includes may be indicated using variables that have been defined on the commandline using the `-D<parameter>=<value>` construct. To make defining actions easy for site authors, Weblounge knows about two special variables:

* `module.root`: the module's root directory inside the site
* `site.root`: the site's root directory

#### Cache directives
The two durations `<recheck>` and `<valid>` support Weblounge in telling the client when to check back for new or updated content created using this action and when to invalidate such content from the internal caching system to force rendering. It is possible to either put in long values indicating milliseconds or, alternatively, following the syntax `xmywzduHvM`, where, x, y, z, u and v indicate

* `x` months
* `y` weeks
* `z` days
* `u` hours
* `v` minutes.

Note that that both recheck and valud times may be further decreased (shortened) by the checkeck and valid times of the template used to render this action, the page's template that the action is being rendered on or by elements that are placed on that page.

**Mandatory:** no

## Image Styles
In image style represents the definition of a variation of an image that is contained in the content repository. Typical variations include scaling and/and cropping. Pagelets and actions will typically make use of image styles to be able to deal with fixed sizes of images.

See the section on [image styles](ImageStyle) to learn more about how image styles work.

	<imagestyles>
	  <imagestyle id="bigimage">
	    <name>Big image</name>
	    <scalingmode>box</scalingmode>
	    <width>800</width>
	    <height>600</height>
	  </imagestyle>
	</imagestyles>

**Mandatory:** no

## Jobs
Jobs are Java classes that implement the `ch.entwine.common.scheduler.Job` interface and provide code that is executed on a regular schedule as defined in the cron expression that is part of the job definition:

See the section on [jobs](Job) to learn more about how jobs work.

	<jobs>
	  <job id="greeter">
	    <name>Job title</name>
	    <class>ch.entwine.weblounge.test.site.GreeterJob</class>
	    <schedule>*/10 * * * *</schedule>
	    <options>
	      <option>
	        <name>name</name>
	        <value>Gandalf</value>
	      </option>
	    </options>
	  </job>
	</jobs>

**Mandatory:** no
	
# Sample
The Weblounge test site contains a number of modules dedicated to different purposes such as simple editing or demonstration of features. Those modules are likely to be a good starting point for any Weblounge site.

	<module id="test" xmlns="http://www.entwinemedia.com/weblounge/3.0/module"
	  xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	  xsi:schemaLocation="http://www.entwinemedia.com/weblounge/3.0/module http://www.entwinemedia.com/xsd/weblounge/3.0/module.xsd">
	
	  <enable>true</enable>
	  <name>Testmodule</name>
	
	  <pagelets>
	    <pagelet id="content" composeable="false">
	      <name>Page content showcase</name>
	      <renderer>file://${module.root}/pagelets/content.jsp</renderer>
	      <recheck>1d10M</recheck>
	      <valid>1w1d1H1M</valid>
	      <includes>
	        <link href="file://${module.root}/css/greeting.css" rel="stylesheet" type="text/css" />
	        <script src="file://${module.root}/scripts/greeting.js" type="text/javascript" />
	      </includes>
	    </pagelet>
	  </pagelets>
	
	  <actions>
	    <action id="greeter">
	      <name>Greetings</name>
	      <class>ch.entwine.weblounge.test.site.GreeterHTMLAction</class>
	      <mountpoint>/greeting-targeted</mountpoint>
	      <page>/test/htmlaction</page>
	      <template>alternate</template>
	      <includes>
	        <script src="file://${module.root}/scripts/greeting.js" type="text/javascript" />
	      </includes>
	    </action>
	  </actions>
	
	  <jobs>
	    <job id="startup">
	      <name>Job title</name>
	      <class>ch.entwine.weblounge.test.site.SiteStartupJob</class>
	      <schedule>@restart</schedule>
	    </job>
	    <job id="greeter">
	      <name>Job title</name>
	      <class>ch.entwine.weblounge.test.site.GreeterJob</class>
	      <schedule>*/10 * * * *</schedule>
	    </job>
	  </jobs>
	
	  <imagestyles>
	    <imagestyle id="none">
	      <name>Original size</name>
	      <scalingmode>none</scalingmode>
	    </imagestyle>
	    <imagestyle id="box">
	      <name>Scale to bounding box</name>
	      <scalingmode>box</scalingmode>
	      <width>250</width>
	      <height>250</height>
	    </imagestyle>
	  </imagestyles>
	
	</module>