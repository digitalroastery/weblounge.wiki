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

The database setup itself is straight forward and consists of four tables only. The following `CREATE TABLE` statments are for MySQL, but they can easily be translated to other database engines:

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

#### Creating users

In order to allow access of a certain user to a site, first create an account for the user in the given site by creating an entry in `user_accounts` that is referencing both the user and the site using their id and login name, respectively. Then add the roles for the user in that site to `user_account_roles`, using the newly created account id as a reference and a context and name for the role, such as `mysite` and `role1`. (note that the context serves as a namespace for roles only and does not have any additional meaning).