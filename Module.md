With experience in other popular CMS you may think you don't need special Modules for your Site. All you wanna do is just publishing some Pages with simple static text content.

In Weblounge although, a Site without at least one Module is more or less useless. All content building blocks, even the simplest one like a text paragraph, is provided by Modules. There are no built in Modules (core modules) provided by Weblounge itself. Every Site has to bring its own Modules.

You don't have to start by scratch anyway. The Weblounge test Site comes with some ready-to-use basic modules which you just can copy & paste over to your own Site.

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