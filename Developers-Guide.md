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

* Implementing User and Role provider