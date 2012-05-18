# The Weblounge Shell
After starting weblounge, you will be greeted with the following prompt:

    weblounge>

If the prompt is not being displayed, hitting `return` will help.

##The site command

###Listing sites

In order to get a list of sites that are currently installed in your weblounge instance, type `site list` at the command prompt:

    $ site list
     Id     State      Name 
    [ 1 ] [ disabled ] weblounge-admin
    [ 2 ] [ enabled  ] blog

The result is a list of sites, each with `id`, `state` and `name`. The id is of special importance since it is used in subsequent commands (see below).

### Site status information

To get more information about a site, simply type `site <id> status` at the command prompt and all of the available status information will be printed to the console:

    $ site <id> status
    identifier: weblounge-admin
    status: disabled
    ...

### Controlling sites

Sites can be controlled with the following commands:

* `site <id> start`
* `site <id> stop`
* `site <id> restart`

## The Cache Command

### Display cache settings

	weblounge> cache list
	[ 1 ]   Weblounge Test Site .................................... ENABLED 
	[ 2 ]   swissunihockey.ch ...................................... ENABLED 
	[ 3 ]   Rivella Games .......................................... ENABLED 

### Clear the cache

To clear the cache for site `swissunihockey.ch`, simply refer to the id that is printed in front:

	weblounge> cache 2 clear
	weblounge> 02:47:55  INFO (CacheServiceImpl:420) Cache 'www' cleared

### Enable the cache

In order to enable the cache for a given site, use the site id and `enable` as the cache command:

	weblounge> cache 2 enable

### Disable the cache

In order to disable the cache for a given site, use the site id and `enable` as the cache command:

	weblounge> cache 2 disable

This will also clear the existing cache, which means that if the cache is enabled later on, the old cache entries are no longer available.