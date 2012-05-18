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

as well as a set of [modules](modules) that add functionality in terms of actions, jobs, composeables and image styles.

## Identifier

The site identifier is used in numerous places throughout the Weblounge ecosystem, therefore it needs to meet these requirements:

   ** Uniqueness: there can only be one single site with a given identifier
   ** Wellformedness: the identifier needs to match this regular expression: `^[a-zA-Z0-9]+[a-zA-Z0-9-_.]*$`

The regular expression makes sure that the site identifier can be used in path names and urls and basically states that it must consist of alphanumeric characters, digits, hyphens, underscores and periods only and needs to start with either an alphanumeric character or a digit, while its minimum length is 1.

    <site id="weblounge-test">

**Mandatory:** yes

## Startup behavior

Depending on the value of the `autostart` tag, the site is either automatically started as soon as it appears within Weblounge or needs to be activated using either the administration tools or the [Weblounge shell](Weblounge Shell).

    <autostart>true|false</autostart>

**Mandatory:** no <br/>
**Default:** `true`

## Implementation class

By default, sites will be using the default implementation that is provided by Weblounge. However, administrators are able to provide their own implementation or an extended version of the default site implementation. Anyway, should an implementation be provided, it needs to implement the `ch.o2it.weblounge.common.site.Site` interface.

    <class>ch.entwine.weblounge.test.site.TestSite</class>

**Mandatory:** no <br/>
**Default:** `ch.entwine.weblounge.common.impl.site.SiteImpl`

## Name

The site name is used in the administrative user interfaces and the Weblounge shell. If it is missing from the site configuration, the site identifier is used instead.

    <name>Weblounge Test Site</name>

**Mandatory:** no <br/>
**Default:** site identifier

## Domains

One or more domains can be served by one site. The urls need to comply with the URL specification [ RFC 2396](http://www.ietf.org/rfc/rfc2396.txt). If the scheme (protocol) or the port is missing, then every protocol (http, https) and every port number will match.

    <domains>
      <url>localhost</url>
      <url>blog.entwinemedia.com</url>
    </domains>

**Mandatory:** yes

## Site administrator

The site administrator is the one login to the site that is always active, unless no password is set. All of the notifications are sent to his e-mail address if specified. Except for the login, which needs to conform to the the regular expression `^[a-zA-Z0-9]+[a-zA-Z0-9-_.]*$`, all fields are optional.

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

Instead of specifying the &lt;name/&gt;, a combination of &lt;firstname/&gt;, &lt;lastname/&gt; is valid as well.

The &lt;language/&gt; field is used to determine the language for notifications that are sent to the administrator.

The properties section can take any number of properties, but is unused as of today.

**Mandatory:** yes

## Languages

The language section specifies the languages that are active for this site, which means that content can be added in any of these languages. At least one language needs to be provided. If multiple languages are specified, one of them should be marked `default`.

    <languages>
      <language default="true">de</language>
      <language>en</language>
    </languages>

**Mandatory:** yes

## Page templates

Page templates define the set of templates that are available to site editors. Except for the id which needs to conform to the the regular expression `^[a-zA-Z0-9]+[a-zA-Z0-9-_.]*$` and the renderer, all fields are optional.

  <templates>
    <template id="default" composeable="true" default="true">
      <renderer>${site.root}/templates/template.jsp</renderer>
      <stage>main</stage>
      <recheck>1d10M</recheck>
      <valid>1w1d1H1M</valid>
      <name language="de">Standard Vorlage</name>
      <name language="en">Default template</name>
    </template>
  </templates>

When a template is marked as being `composeable`, it will show up in the editors user interface and can be selected as the template for a new page (default). Switching this value to `false` will hide it, but still make it available to other parts of the system, such as [actions](actions) or [jobs](Job).
  
The `<renderer>` can either be specified as full urls or relative to the site root directory. In this case, the path needs to be started with `${site.root}`.

The tag `<stage>` defines the main editing area (composer) on this page and is used for [HTML action](HTML Action) implementations.

The two durations `<recheck>` and `<valid>` support Weblounge in telling the client when to check back for new or updated content created using this template and when to invalidate such content from caching systems.

**Mandatory:** no
