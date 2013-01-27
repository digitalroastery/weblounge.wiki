# Developers Guide

Weblounge's biggest strength lies in the flexiblity that it offers when it comes to adding custom code to both Weblounge itself and sites running inside of Weblounge. This guide offers a list of documents that describe how to get started customizing Weblounge to your needs.

## Site startup

* Writing a custom site activator

## Accessing OSGi services

* Through the site
* Through the site activator

## Working with Databases

Weblounge comes with support for OpenJPA, a persistence framework enabled for OSGi. The framework can easily be used by [registering data sources](Registering-Data-Sources) in the OSGi container and then [referencing them from within a Weblounge site](Using-Data-Sources).

## Using Weblounge security

An introductory document to [Weblounge Security](Security) explains the basics of the security architecture and details how to configure it, turn it on or off.

Weblounge offers [users and roles](Users and Roles) as two basic concepts for securing content and restricting access to resources. 

The next article shows how the site is secured by means of Spring Security configuration and user and role management and details the approach of adjusting the [Site Security](Site Security) by writing a custom directory provider and adjusting the Spring Security configuration.

An introduction to the functionality and usage of the [SQL Directory Provider](SQL Directory Provider) as an easy way of managing a set of users in Weblounge's default user directory rounds off the security related set of articles.