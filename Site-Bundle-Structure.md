# Site Layout

Weblounge imposes naming conventions when it comes to creating a site folder. In addition to this, there are best practices in place that make recommendations on where to put certain elements.

![site.png](http://s3.amazonaws.com/entp-tender-production/assets/03886095b3c45972cbcb6464476e69fbe594bd55/site_normal.png)

### site.xml

The site descriptor *must* be named `site.xml`, otherwhise the site will not be recognized by weblounge and therefore not be loaded. Please refer to the [site descriptor](Site Descriptor) section of this document to learn what the site descriptor looks like.

### i18n

The `i18n` directory is a well-known directory that is used to provide internationalization support for your site.

### modules

The `modules` directory must be used to place module definitions and resources. See the section on [modules](modules) to learn how to create and use modules.

### templates

Templates are referenced from within the site descriptor and the name of this directory is just a recomendation. As long as you adjust the path in `site.xml` as well, you are free to put your templates wherever you want to.

### web

This directory is used to serve your site's static content like images, scripts and stylesheets. It's name is well known to the system and can be referenced by putting `${site.webroot}` into templates and configuration files.