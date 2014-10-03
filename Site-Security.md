# Adjusting the Site Security

Weblounge uses [Spring Security](http://www.springsource.org/spring-security) as the security layer, which allows for a rich set of possibilities when it comes to tying in any kind of authentication and authorization providers. It also offers quite some flexibility when it comes to choosing which urls should be accessible by which users, based on roles that a users has.

Therefore, adjusting the security behavior of a Weblounge site involves up to two steps:

1. Providing user logins and roles
2. Registering a custom Spring Security configuration for the site

Reading up on [security in Weblounge](Security) in general will most likely help understand what is going on below.

## Providing user logins and roles
### Using the SQL user directory
The [SQL user directory](SQL User Directory) which is capable of storing user accounts and roles in a database is already part of Weblounge. It comes with a REST interface and is ready to be used.

### Implementing a custom user directory
Implementing your own user directory is straight forward. Create an implementation of `ch.entwine.weblounge.common.security.DirectoryProvider` that is capable of loading users and register it as a service. The api is simple enough and provides means for loading users, identifiying the directory and translating roles between existing directories and weblounge roles.

Following is an example implementation.

    public class school implements DirectoryProvider {

First is a declaration of the directory's realm or context along with the roles that are known inside this directory (student and teacher).

      /** Context name of this directory */
      public static final String CONTEXT = "school";

      /** Student role */
      public static final Role STUDENT = new RoleImpl(CONTEXT, "student");

      /** Teacher role */
      public static final Role TEACHER = new RoleImpl(CONTEXT, "teacher");

The first method `getIdentifier()` is straight forward and uses the directory context to return a unique identifier for this diretory. The identifier is used to connect users and the directories that created them (see the implementation of `loadUser()` below).

      public String getIdentifier() {
        return CONTEXT;
      }

This is the central part of the directory implementation. It first checks (using pseudocode) if the user is known and part of the active user base. If that is not the case, `null` is returned and Weblounge will keep asking other directories for that user. If the user is known, then a user object is created with a reference to the creating directory by means of supplying the directory identifier.

Once the user is created, roles and password need to be set as public and private credentials. Make sure to provide the correct `DigestType` with the password, it should be one of `plain` or `md5`.

      public User loadUser(String login, Site site) {
        if (!userIsKnown())
          return null;
    
        // Create the user
        UserImpl user = new UserImpl(login, CONTEXT);
    
        // Set roles
        if (userIsStudent(login))
          user.addPublicCredentials(STUDENT);
        else if (userIsTeacher(login))
          user.addPublicCredentials(TEACHER);
      
        // Set the password
        user.addPrivateCredentials(new PasswordImpl(getPassword(), DigestType.plain));

        return user;
      }

This method lists all roles that this directory is potentially assigning to its users and is used to populate editors that allow for editing of users and their properties. Only return those roles that need to be visible, feel free to hide what is not needed outside of this directory.

      public Role[] getRoles() {
        return new Role[] { STUDENT, TEACHER };
      }

The following method is translating Weblounge roles to local roles. For example, if Weblounge needs to store data that is readable by a Publisher from the "school" realm, it will provide the `PUBLISHER` role to this method and store the returned value with the data. This way, user directories aren't required to assign system roles to their users.

      Role getLocalRole(Role role) {
        if (SystemRole.PUBLISHER.equals(role))
          return TEACHER;
        return STUDENT; 
      }

This method will do the exact opposite and take a role that is local to the directory and return the set of sstem roles that a user with these roles should have. In the implementation, a `TEACHER` is considered to have publishing rights.

      Role[] getSystemRoles(Role role) {
        if (TEACHER.equals(role))
          return SystemRole.PUBLISHER;
        return SystemRole.GUEST;
      }
  
    }

#### Using the roles in a Spring Security configuration
With this implementation, users will be able to log in and you are able to use the directory's roles in the site's custom Spring Security configuration (see next section).

## Registering a custom Spring Security configuration
Custom security configurations are easy to register. Just put the configuration file into the site bundle, preferably into a directory that is not exposed via HTTP such as `/src/main/resources/security/security.xml` and 
register it in the `site.xml` configuration file like this:

```
<security>
  <configuration>file://${bundle.root}/security/security.xml</configuration>
  ...
</security>
```

The default configuration, available in the [Weblounge source tree](https://github.com/entwinemedia/weblounge/blob/master/modules/weblounge-security/src/main/resources/security/security.xml) will make for a good starting point. Then start adding custom rules such as 

    <!-- Protect the grades page to only allow teachers -->
    <sec:intercept-url pattern="^/grades.*" access="school:teacher"/>

#### Further reading
Note that [Spring Security](http://www.springsource.org/spring-security) offers a vast amount of power which is outside of the scope of this documentation. Things like logout urls, role specific welcome pages and the like are easy to achieve. Make sure to spend some time diving into this powerful framework to get the most out of it. 