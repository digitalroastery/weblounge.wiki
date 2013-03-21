Weblounge consists of a number of technological layers that together form the application. Below is a short introduction to each of these layers in order to make developers and adopters familiar with the set of technologies needed to develop in and operate Weblounge.

# Backend

**Java 1.6 Enterprise Edition**

[Java Platform, Enterprise Edition (Java EE) 6](http://www.oracle.com/technetwork/java/javaee/overview/index.html) is the industry standard for enterprise Java computing. About 80% of the Weblounge codebase is written in Java and based on the libraries that ship with or have been built on Java EE 6.

**OSGi**

[OSGi technology](http://www.osgi.org/Technology/) is a set of specifications that defines a dynamic component system for Java. These specifications reduce software complexity by providing a modular architecture for large-scale distributed systems as well as small, embedded applications. 

Weblounge as an application is comprised of a number of OSGi services that are running in an OSGi container. Out of the box, Weblounge is running inside of [Apache Felix](http://felix.apache.org).

**REST endpoints**

Weblounge is using [JAX-RS](http://en.wikipedia.org/wiki/Java_API_for_RESTful_Web_Services), a Java programming language API api for [RESTful services](http://en.wikipedia.org/wiki/Representational_State_Transfer).

**Java Persistance API**

Weblounge brings support for datasources based on [JPA 2.0](http://en.wikipedia.org/wiki/Java_Persistence_API) by running [Apache OpenJPA](http://openjpa.apache.org), which allows for using basically any SQL compliant database engine as the storage backend.

**Spring Security**

The HTTP(s) based security aspects are handled by the authentication and access control framework [Spring Security](http://www.springsource.org/spring-security). This framework allows for integration with most authentication and authorization systems available such as OpenID, CAS, X.509, LDAP, Shibboleth etc.

**ImageMagick**

In order to create previews and scaled versions of images, the image processing library [ImageMagick](http://www.imagemagick.org/) is used. The software is available on many platforms and can create, edit, compose, or convert bitmap images, as well as reading and writing images in a variety of formats (over 100).

**PhantomJS**

This headless HTTP browser is used to create image previews of webpages that are used in the page browser.

# Frontend

For rendering of client facing HTML code, Weblounge relies on Java Server Pages. From there, site designers have full freedom to choose whatever client side frameworks (Javascript, Cascading Style Sheets etc.) they feel comfortable with.

**Java Server Pages**

Weblounge is performing its rendering tasks using [Java Server Pages](http://www.oracle.com/technetwork/java/javaee/jsp/index.html) templates as well as JSP snippets, supported by a small tag library.