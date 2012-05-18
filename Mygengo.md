Weblounge has built in support for internationalization (see [Internationalization](Internationalization)). Use the i18n feature in your site is one thing, keeping the i18n translation files up to date an other. Therefore Weblounge comes with built in support for the myGengo translation tool.

## About myGengo

[myGengo](http://mygengo.com) is a no-cost online service for managing translation files (aka i18n files). It allows multiple users to translate countless i18n strings into the desired languages. myGengo supports several i18n file formats for import and export, including the Android format, which is also used by Weblounge.

## Setup myGengo

First of all, you have to create a free account for the [myGengo String](http://mygengo.com/string/) service. Then, add a new project. Each project holds multiple sections. Each section results in a distinct i18n file (respectively in one for each language). Adjust the 'Section Code' to the following format:

`<siteid>_site` for the site wide i18n strings or `<siteid>_module_<moduleid>` for module specific translations.

## Configure myGengo Maven plugin

Importing the newest i18n strings from myGengo into your site is painless - Weblounge comes with a myGengo import Maven plugin! Before using it for the first time, you have to add the following configuration to your sites pom.xml:

  <build>
    <plugins>
      <plugin>
        <groupId>ch.entwine.weblounge</groupId>
        <artifactId>weblounge-i18n-mygengo</artifactId>
        <version>3.0.0</version>
        <configuration>
          <site>yoursitesid</site>
          <site-root>src/main/resources/site</site-root>
          <mygengo-url>path-to-the-myGengo-export-file</mygengo-url> <!-- copy link from Dashboard > Download files > All languages -->
        </configuration>
      </plugin>
    </plugins>
  <build>

## Start the import

Now, importing the i18n files is as easy as calling `mvn ch.entwine.weblounge:weblounge-i18n-mygengo:import` on your site!