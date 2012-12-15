# Weblounge Security

Weblounge uses [Spring Security](http://www.springsource.org/spring-security), an immensely powerful and versatile framework, to implement authentication and authorization. Upon startup, Weblounge registers a security filter as part of the [servlet filter chain](http://docs.oracle.com/javaee/6/api/javax/servlet/FilterChain.html) that is intercepting requests and making sure the requesting client has the necessary roles to access the resource in question.

## Enabling and disabling security

Security in Weblounge can be turned on and off, simply be navigating to `/etc/services` and editing the configuration file `ch.entwine.weblounge.security.properties`:

    # Enable or disable weblounge security by setting this property to "true" or
    # "false". Security is on by default.
    security.enabled=true
    
Set `security.enabled` to either `true` or `false`, then restart Weblounge. If set to `false`, no security restrictions apply and any user can simply add `?edit` to any page to start editing. When security is turned on, this action requires the role `weblounge:editor` to be assigned to the current user.

## Overwriting the default security rules for all sites

The default security rules are implemented as a [bundle fragment](http://wiki.osgi.org/wiki/Fragment), and can thus easily be replaced by another bundle fragment shipping a different security configuration file. The fragment is configured to inject the configuration into the `weblounge-kernel` bundle, which is responsible for registering Spring Security in the filter chain.

This is the relevant part from the `weblounge-security` POM that is declaring the bundle to be a fragment and to attach to the host bundle `${project.groupId}.kernel`:

    <build>
      <plugins>
        <plugin>
          <groupId>org.apache.felix</groupId>
          <artifactId>maven-bundle-plugin</artifactId>
          <configuration>
            <instructions>
              <Bundle-SymbolicName>${project.groupId}.security</Bundle-SymbolicName>
              <Fragment-Host>${project.groupId}.kernel</Fragment-Host>
            </instructions>
          </configuration>
        </plugin>
      </plugins>
    </build>

The declaration basically leads to all resources of the fragment bundle being visible in the host bundle. Please make sure to read up on fragment bundles on the [OSGi wiki](http://wiki.osgi.org/wiki/Fragment), as this exmample provides a very simplyfied and stripped down view only.

In order to customize that default set of rules, simply use  `weblounge-security` as a bundle template and work your way from there. Then remove `weblounge-security` from your installation and replace it with your customized fragment bundle.

## Overwriting the default security rules for a single site

Weblounge registers default set of rules to protect common resources such as the RESTful services or the [Apache Felix Web Console](http://felix.apache.org/site/apache-felix-web-console.html) as well as to prevent just any user from editing content, and these rules are being put in place as soon as security is turned on (see above).

If these rules are not sufficient, i. e. parts of a site need to be protected and require special roles in order to be accessed, a site authors may choose to register their own security configuration, which is done according to the following steps:

1. Add the security configuration to the site bundle
2. Activate that security configuration in the site descriptor
3. Add all relevant imports to the site POM

### Creating a security configuration

As mentioned in the introduction, Weblounge uses [Spring Security](http://www.springsource.org/spring-security) to implement authentication and authorization, hence the security configuration really is a Spring Security configuration file with a little bit of OSGi added into the mix. The default security configuration is available from the [code repository](https://github.com/entwinemedia/weblounge/blob/master/modules/weblounge-security/src/main/resources/security/security.xml) and is ready to serve as a template for a customized setup.

For example, in order to protect the page /my-private-page, simply add the following configuration snippet to the original configuration file right before the general rule that opens up all pages to public access.

    <!-- The rest of the editor functionality needs to be protected -->
    <sec:intercept-url pattern="^/my-private-page.*" access="myroles:owner"/>
    
    <!-- Don't bother about the rest -->
    <sec:intercept-url pattern="^/.*" access="weblounge:guest"/>

Now all you need to do is provide a way for a user to obtain role `myroles:owner`, which can be done by registering a role provider (see below).

### Activating a security configuration in the site descriptor

In the site descriptor, add the configuration to the `&gt;security&lt;` section. Use `file://${site.root}/path/to/configuration` if the security configuration is located inside the bundle's site directory or `file://${bundle.root}/path/to/configuration` if the configuration is located relative to the root of the bundle.

    <security>
      <configuration>file://${bundle.root}/security/security.xml</configuration>
      <administrator>
        <login>testadmin</login>
        <password type="plain">secret</password>
        <name>Web Office</name>
        <email>weboffice@nowhere.com</email>
      </administrator>
    </security>

Note that Weblounge will never expose the configuration through the url space (see "Protected resources" below). However, it is still recommended to place the security configuration outside of the `site` directory, e. g. into `file://${bundle.root}/security/security.xml`.

### Adding the imports required by Spring Security to the POM

When Weblounge is instantiating the Spring Security filter chain, it needs to be able to locate all classes that are somehow (directly or indirectly) referenced in the security configuration:

#### Kernel

The two custom filters `healthCheckFilter` and `userContextFilter` are needed to provide support for load balancers as well as determining the correct user and his roles. Both filters are provided by the `weblounge-kernel` module:

    ch.entwine.weblounge.kernel.security,

#### Spring Security

Obviously, a number of imports are necessary from Spring Security as well as referenced Spring frameworks such as `beans`, `dao` and `osgi`:

    org.springframework.beans,
    org.springframework.beans.factory,
    org.springframework.beans.factory.config,
    org.springframework.beans.factory.support,
    org.springframework.beans.factory.xml,
    org.springframework.context,
    org.springframework.context.annotation,
    org.springframework.dao,
    org.springframework.osgi.context;version="1.2.1",
    org.springframework.osgi.context.support;version="1.2.1",
    org.springframework.security,
    org.springframework.security.access,
    org.springframework.security.access.event,
    org.springframework.security.access.vote,
    org.springframework.security.authentication,
    org.springframework.security.authentication.event,
    org.springframework.security.config,
    org.springframework.security.core,
    org.springframework.security.core.userdetails,
    org.springframework.security.core.userdetails.cache,
    org.springframework.security.core.userdetails.memory,
    org.springframework.security.web,
    org.springframework.security.web.authentication,
    org.springframework.security.web.authentication.www,
    org.springframework.util,

Note that these imports will get you started with the default security configuration. As soon as custom authentication and authorization mechanisms are installed, the list of imports may vary.

## User and Role Provider

Once a user has hit the Spring Security filter, and Spring Security decides that there needs to be log in because the requested resource is protected by a role that the current user does not have, the Weblounge Directory Service will be asked to provide a user that matches the given login and password, and enriched with the set of roles that this user owns.

In order to provide custom users and roles, a `ch.entwine.weblounge.common.security.DirectoryProvider` needs to be implemented and registered in the OSGi service registry, for example using [Declarative Services](http://wiki.osgi.org/wiki/Declarative_Services) (DS):

    <scr:component xmlns:scr="http://www.osgi.org/xmlns/scr/v1.1.0"
        immediate="true"
        name="Custom Directory Provider">
        <implementation class="com.mysite.CustomDirectoryProvider" />
        <property name="service.description" value="Custom Directory Provider" />
        <property name="service.pid" value="ch.entwine.weblounge.sqldirectory" />
        <service>
            <provide interface="ch.entwine.weblounge.common.security.DirectoryProvider" />
        </service>
    </scr:component>

This component registration will then picked up by Weblounge and is used during user authentication. Amongst a couple of other methods, this one will do the heavy lifting (pseudo code):

    public User loadUser(String login, Site site) {
        User user = getUserFromDatabase(login, site);
        Role[] roles = getUserRolesFromDatabase(login, site);
        for (Role role : roles {
            user.addPublicCredential(role);
        }
    }

Those of you looking for a more complete example to get started may take a look at the source of the `weblounge-security-sql` bundle, which implements a simple directory provider based on a SQL database.

### SQL User and Role Provider

The `SQLDirectoryProvider` is launched when the `weblounge-security-sql` bundle is installed and provides a simple but effective implementation of a directory provider which will load users and roles from a SQL database.

#### Configuration

The SQL directory provider is configured at `/etc/services/ch.entwine.weblounge.sqldirectory.properties` with the usual set of keys and values:

    # Driver class used to connect to the database, e. g. com.mysql.jdbc.Driver
    sqldirectory.driver=
    
    # Url to the database, e. g. jdbc:mysql://myserver:3306/weblounge
    sqldirectory.url=
    
    # Database user name
    sqldirectory.user=
    
    # Database password
    sqldirectory.password=

Use these fields to provide the driver (which needs to be deployed in your OSGi container), connection string to the datbase, username and password. Weblounge will try to connect to the database as soon as the `sqldirectory.url` field is configured to a non-blank value.

#### Database setup

The database setup itself is straight forward and contains of four tables only:

    CREATE TABLE `sites` (
      `id` varchar(100) NOT NULL,
      `name` varchar(100) NOT NULL,
      PRIMARY KEY (`id`)
    )
    
    CREATE TABLE `user_account_roles` (
      `id` int(11) unsigned NOT NULL AUTO_INCREMENT,
      `user_account_id` int(11) NOT NULL,
      `context` varchar(100) NOT NULL,
      `rolename` varchar(100) NOT NULL,
      PRIMARY KEY (`id`)
    )
    
    CREATE TABLE `user_accounts` (
      `id` int(11) unsigned NOT NULL AUTO_INCREMENT,
      `site_id` varchar(100) NOT NULL,
      `user_id` varchar(100) NOT NULL,
      `enabled` tinyint(1) NOT NULL DEFAULT '1',
      `lastlogin_date` timestamp NULL DEFAULT NULL,
      `lastlogin_ip` varchar(100) DEFAULT NULL,
      PRIMARY KEY (`id`)
    )
    
    CREATE TABLE `users` (
      `id` varchar(100) NOT NULL,
      `firstname` varchar(100) NOT NULL,
      `lastname` varchar(100) NOT NULL,
      `password` varchar(200) NOT NULL,
      `initials` varchar(5) NOT NULL,
      `email` varchar(100) NOT NULL,
      PRIMARY KEY (`id`)
    )

The `sites` table contains all sites with a site identifier, while the `users` table obviously contains all users that potentially need access to any of the sites.

In order to allow access of a certain user to a site, first create an account for the user in the given site by creating an entry in `user_accounts` that is referencing both the user and the site using their id and login name, respectively. Then add the roles for the user in that site to `user_account_roles`, using the newly created account id as a reference and a context and name for the role, such as `mysite` and `role1`. (note that the context serves as a namespace for roles only and does not have any additional meaning).

## Protected resources

Weblounge bundle resources are available through the url space of a site if they are located inside the `/site` directory. Assuming the site has the identifier `mysite` and is reachable through `http://mysite.com`, then a file readme.txt placed inside the `/site` directory will be reachable through [http://mysite.com/weblounge-sites/mysite/readme.txt](http://mysite.com/weblounge-sites/mysite/readme.txt).

However, a number of subdirectories and resources are explicitly protected and cannot be accessed:

#### Site

* `/classes`
* `/conf`
* `/doc`
* `/i18n`
* `/lib`
* `/site.xml`
* the site's security configuration (from the `<security><configuration>` element in `site.xml`).

#### Module

* `/classes`
* `/conf`
* `/doc`
* `/i18n`
* `/lib`
* `/module.xml`