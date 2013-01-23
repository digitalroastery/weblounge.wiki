# Configuration Guide

## Content Repository

Weblounge supports multiple implementation of the content repository service. By default, it will store site content on the file system, but there are other options.

[Read More](Content Repository Configuration)

## Load Balancing

Weblounge has been enhanced to perform well in high performance environments where a load balancer is used to distribute the load evenly amongst multiple installations of Weblounge.

[Read More](Load Balancing)

## Weblounge running behind Apache Httpd and over SSL

A common deployment scenario is to run Weblounge over HTTPS with SSL support. This can be achieved either by configuring SSL support in Weblounge's underlying framework Apache Felix, or by running Weblounge behind Apache HTTPd.

[Read More](SSL with Apache Httpd)