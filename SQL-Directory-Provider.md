# Using the SQL directory provider

Weblounge out of the box ships with a default directory provider that is backed by a SQL database. There are tables for accounts, sites, and roles, so the directory is capable of providing user logins as well as roles for the logged in entities. The implementation uses the Java Persistence API and the OSGi Blueprint specification to achieve database connectivity.

## Database connectivity
### Data source definition
The datasource that is used to connect to the database needs to be registered with the jndi name `jdbc/weblounge` and its configuration can be examined and changed in `etc/datasource/weblounge-ds.xml`. The two interesting parts in this configuration file are the actual datasource definition as well as the publishing of that datasource.

First, the default database driver (H2) is configured and named `webloungeDatasource`:

    <!-- The H2 database root is located at <work directory>/work/db  --> 
    <bean id="webloungeDatasource" class="org.h2.jdbcx.JdbcDataSource">
      <property name="URL" value="jdbc:h2:work/db/weblounge"/>
      <property name="user" value="sa"/>
      <property name="password" value=""/>
    </bean>

When taking a look at the actual file, you will see that there are corresponding driver definitions for MySQL and PostgreSQL as well and others may be aded easily as well, go ahead and pick your poison. By default, the H2 database will be used and its data will be stored inside the Weblounge work directory. Note that it is not recommended to use this setup in production. Instead, make sure to [install a suitable driver](Database) and use your database server of choice.

Next, the database driver is referenced in the datasource definition, which is being published in the OSGi registry under the name `jdbc/weblounge`, which is referred to by the persistence units.

    <service ref="webloungeDatasource" interface="javax.sql.DataSource">
      <service-properties>
        <entry key="osgi.jndi.service.name" value="jdbc/weblounge" />
      </service-properties>
    </service>

The Blueprint definition itself is loaded using a corresponding File Install configuration at `etc/load/org.apache.felix.fileinstall-datasource.cfg`. This rather complicated setup allows for all the flexibility that is needed with regards to the database backend. As long as the database ends up being registered in the OSGi registry with the name `jdbc/weblounge`, it will be used by the persistence units that are referring to it.

At the same time, this setup is an impressive example of a number of OSGI services and JPA working hand in hand to make the magic happen.

### Table creation
The JPA persistence unit `weblounge.security` is defined so that the data structures are created automatically upon first use if the data source supports it. The tables that are being created are the following:

* directory_site
* directory_account
* directory_role

## Managing user accounts
Management of the user directory can be done both through direct manipulation of the SQL database as well as (and preferably) through a RESTful API that that comes with it. 

### RESTful API
The endpoint documentation can be reached at /system/weblounge/users/docs. Note that some of the methods are intended to be used by the logged in user (such as the one for updating the user profile or the passowrd) while others like creating a new user require the client to be authorized through the `weblounge:siteadministrator` role.

#### Retrieve directory statistics
`GET /`

Returns the current status and statistics for the user directory.

#### Enable logins
`PUT /status`

Generally enables login through this user directory. Users that are set to `disabled` are still not able to login. The current general login status can be determined with a `GET /`.  This method requires the `weblounge:siteadministrator` role.

#### Disable logins
`DELETE /status`

Generally disables login through this uer directory. This method is intended to serve maintenance scenarios where a system engineer may want to make sure that nobody can log into the system.  This method requires the `weblounge:siteadministrator` role.

#### Creating a new user
`POST /account`

_Parameters_

* login
* password
* e-mail

Creates a new account with the given username, password and e-mail address. The user can immediately be used to log in, but unless the uer is being assigned roles, it is the same as an unauthenticated user. Data structures are in place to support account activation (and automated elevation of the user) but no implementation is in place yet.

#### Updates a user
`PUT /acount/{account}`

Updates the account properties such as the owner's name, e-mail etc. This method can only be called by the user itself or a user with role `weblounge:siteadministrator`.

#### Updates a password
`PUT /acount/{account}/password`

Updates the account password. This method can only be called by the user itself or a user with role `weblounge:siteadministrator`.

#### Updates a challenge
`PUT /acount/{account}/challenge`

Updates the account challenge and the corresponding response. This method can only be called by the user itself or a user with role `weblounge:siteadministrator`.

#### Delete a user
`DELETE /account/{account}`

Deletes the user account. This method can only be called by the user itself or a user with role `weblounge:siteadministrator`.

#### Enable a user
`PUT /account/{account}/status`

Enables the account so that the user can log in. Note that login will not work if the user directory as a whole is disabled. This method can only be called by a user with role `weblounge:siteadministrator`.

#### Disable a user
`DELETE /account/{account}/status`

Disables the account to no longer allow the user to log into it. This method can only be called by a user with role `weblounge:siteadministrator`.

#### Add a role
`POST /account/{account}/roles/{context}`

_Parameters_

* Role name

Adds the role with the given role name and context to the user. This method can only be called by a user with role `weblounge:siteadministrator`.

#### Remove a role
`DELETE /account/{account}/roles/{context}

_Parameters_

* Role name

Removes the given role from the user. This method can only be called by a user with role `weblounge:siteadministrator`.

## Encryption
Since databases are easy to examine (for example by a system engineer performing maintenance on the database), the directory implementation is storing passwords and responses to challenges as MD5 hashes. This first of all means that spoofing of passwords through individuals that have access to the database becomes more difficult (the passwords are not salted, which is unfortunate but not easy to change due to the way Spring Security is generating its MD5 hashes).

On the other hand, it means that proper configuration is needed in order to prevent login failures due to the fact that MD5 hashes are being compared to plain text passwords. This configuration is the topic of the following section.

### To hash or not to hash
When a user enters a password into a login form, the authentication layer Spring Security will keep login and password and ask Weblounge to provide a user object that matches the login name. Once that user is found, it will then try to compare the passwords. Of course Spring Security has no means of detecting whether it is looking a tn MD5 hash or a plain text password, so it needs to be told whether to - in general - go with the plain text password that the user provided or convert them to MD5 hashes before the comparison with the user object's password (or hash).

This configuration needs to be performed in two places: First in the site's Spring security configuration and second in the site definition (site.xml).

#### Spring security configuration
The relevant portion that deals with password hashing is the definition of the "Authentication Manager". On one hand, it is specifying which service to use when asking the application for user objects, on the other hand it is specifying whether the passwords returned by these user objects are expected to be plain text or MD5.

    <sec:authentication-manager>
      <sec:authentication-provider user-service-ref="userDetailsService">
        <sec:password-encoder hash="md5"/>
      </sec:authentication-provider>
    </sec:authentication-manager>

Note that because the SQL directory provider is a standard part of Weblounge that is storing its password in a hashed form, the default  security configuration is configured to pass hashes of the actual passwords into the password comparison mechanisms since obviously a plain text password coming from a login form can be converted to an md5 hash but not the other way round.

#### Site definition
The matching part to the Spring Security configuration is the `<digest>` element in the site definition `site.xml`. It can be set to `plain` or `md5` and should match what was configured in Spring Security:

    <security>
      <configuration>file://security.xml</configuration>
      <digest>md5</digest>
      <administrator>
        ...
      </administrator>
    </security>

#### Settings (in)compatibility

It is important to understand that even if a site defines `md5` as its digest type, an individual user directory may still return plain text passwords (Weblounge will take care of the conversion prior to the password being handed out to Spring Security). On the other hand, as stated previously, if for one reason or another, Spring Security is configured to use plain text passwords, then users provided by user directories that only return md5 hashes will not be able to log in because Weblounge can't create a plain password off the md5 hash.