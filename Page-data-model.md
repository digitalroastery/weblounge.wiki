# Page data model

In most sites, pages are the widest used resource type. As all resources they are build by a header and a body.

## Header

Beside the generic properties each resource type "inherits", a page has the following additional information in its header:

* Template to render this page with
* The page type (e.g. news, article, ...)

## Body

The contains the data visible when browsing a page. It is ordered by composers and pagelets.

### Composer

A composer is the container for the data of a page. Beside other areas of a page which may be static and given by the page template, composers are the areas of a page which are in fact "composable". Each page must have at least one composer but it may have as many as necessary.

Each composer on a site must be unique by its identifier.

### Pagelet

Visit the [Pagelets wiki page](Pagelets.md) for more information about pagelets.

## Serialization types

Currently, the only supported serialization type is XML. There are plans to add a JSON serialization form but it is not specified yet.

### XML

```XML
<?xml version="1.0"?>
<page id="4bb19980-8f98-4873-a813-000000000001" path="/" version="live">
  <head>
    <template>welcome</template>
    <promote>true</promote>
    <index>true</index>
    <metadata>
      <title language="de"><![CDATA[Seitentitel]]></title>
      <title language="fr"><![CDATA[Il titre de la page]]></title>
      <description language="de"><![CDATA[Beschreibung]]></description>
      <description language="fr"><![CDATA[Déscription]]></description>
      <subject><![CDATA[Other
topic]]></subject>
      <subject><![CDATA[This subject]]></subject>
      <type><![CDATA[Text]]></type>
      <coverage language="de"><![CDATA[Zürich]]></coverage>
      <coverage language="fr"><![CDATA[Zurich]]></coverage>
      <rights language="de"><![CDATA[Copyright 2009 by T. Wunden]]></rights>
    </metadata>
    <created>
      <user id="hans" realm="testland"><![CDATA[Hans Muster]]></user>
      <date>2009-01-07T19:05:41Z</date>
    </created>
    <modified>
      <user id="amelie" realm="testland"><![CDATA[Amélie
Poulard]]></user>
      <date>2009-02-18T21:06:40Z</date>
    </modified>
    <published>
      <user id="hans" realm="testland"><![CDATA[Hans
Muster]]></user>
      <from>2006-05-05T16:58:21Z</from>
    </published>
    <security>
      <owner>
        <user id="testadmin" realm="weblounge"><![CDATA[Web
Office]]></user>
      </owner>
    </security>
  </head>
  <body>
    <composer id="main">
      <pagelet module="text" id="title">
        <security>
          <owner>
            <user id="hans" realm="testland"><![CDATA[Hans
Muster]]></user>
          </owner>
        </security>
        <created>
          <user id="hans" realm="testland"><![CDATA[Hans Muster]]></user>
          <date>2009-01-07T19:05:41Z</date>
        </created>
        <published>
          <user id="hans" realm="testland"><![CDATA[Hans Muster]]></user>
          <from>2009-01-07T19:05:41Z</from>
        </published>
        <locale language="de" original="true">
          <modified>
            <user id="hans" realm="testland"><![CDATA[Hans Muster]]></user>
            <date>2009-01-07T19:05:41Z</date>
          </modified>
          <text id="keyword"><![CDATA[Neu]]></text>
          <text id="lead"><![CDATA[Technik]]></text>
          <text id="tag"><![CDATA[Neu]]></text>
          <text id="tag"><![CDATA[Technik]]></text>
          <text id="title"><![CDATA[Friedrich
Nietzsche]]></text>
        </locale>
        <locale language="fr">
          <modified>
            <user id="amelie" realm="testland"><![CDATA[Amélie
Poulard]]></user>
            <date>2009-02-18T21:06:40Z</date>
          </modified>
          <text id="keyword"><![CDATA[Nouveau]]></text>
          <text id="lead"><![CDATA[Technique]]></text>
          <text id="title"><![CDATA[Friedrich Nietzsche]]></text>
        </locale>
        <properties>
          <property id="author"><![CDATA[Gandalf der Weise]]></property>
          <property id="date"><![CDATA[01.04.2011]]></property>
        </properties>
      </pagelet>
      <pagelet module="test" id="content">
        <security>
          <owner>
            <user id="hans" realm="testland"><![CDATA[Hans
Muster]]></user>
          </owner>
        </security>
        <created>
          <user id="hans" realm="testland"><![CDATA[Hans Muster]]></user>
          <date>2009-01-07T19:05:41Z</date>
        </created>
        <published>
          <user id="hans" realm="testland"><![CDATA[Hans Muster]]></user>
          <from>2009-01-07T19:05:41Z</from>
        </published>
        <locale language="de" original="true">
          <modified>
            <user id="hans" realm="testland"><![CDATA[Hans Muster]]></user>
            <date>2009-01-07T19:05:41Z</date>
          </modified>
          <text id="credits"><![CDATA[Friedrich Nietzsche]]></text>
          <text id="tag"><![CDATA[Neu]]></text>
          <text id="tag"><![CDATA[Technik]]></text>
          <text id="title"><![CDATA[Ein amüsanter Titel]]></text>
        </locale>
        <locale language="fr">
          <modified>
            <user id="amelie" realm="testland"><![CDATA[Amélie Poulard]]></user>
            <date>2009-02-18T21:06:40Z</date>
          </modified>
          <text id="tag"><![CDATA[Nouveau]]></text>
          <text id="tag"><![CDATA[Technique]]></text>
          <text id="title"><![CDATA[Un titre joyeux]]></text>
        </locale>
        <properties>
          <property id="headline"><![CDATA[true]]></property>
          <property id="tags"><![CDATA[a]]></property>
          <property id="tags"><![CDATA[b]]></property>
        </properties>
      </pagelet>
    </composer>
  </body>
</page>
```