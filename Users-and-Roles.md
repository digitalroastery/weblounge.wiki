# Users and roles

Weblounge uses [Spring Security](http://www.springsource.org/spring-security) as the security layer, which allows for a rich set of possibilities when it comes to tying in any kind of authentication and authorization providers. It also offers quite some flexibility when it comes to choosing which urls, functions or even parts of a page should be accessible by which users.

When users hit the login page, enter their credentials and hit the "Login" button, Spring Security is asking back to Weblounge to find a user object for the login credentials that have just been provided. Weblounge then goes through its list of directory providers, presenting the username and site and asking for a corresponding user.

If one of the directory implementations recognizes that username, it creates a user object and adds all roles as public credentials and the corresponding password as a private credential, then returns it to Weblounge and the the Spring Security authentication layer. Spring Security will then compare the passwords and either log the user in or deny login.

### User
From that description it should immediately be obvious what needs to be done in order to allow for a certain user to be able to log in: Either add the user, its password and its roles to the data store of an existing directory like "SQL Directory Provider", or implement a new directory provider that is able to load user information based on a username and return it as a user object, e. g. from an LDAP directory.

### Roles
Once the user object has been located and created, the question remains what the user is allowed to do. This is determined by looking at the set of roles that are owned by the user as public credentials. For example, if a user needs the right to publish a page, then the role `weblounge:publisher` is required, where "weblounge" is the role context and "publisher" is the role name

Weblounge knows about a fixed set of roles located in the `weblounge` context, which can be found as constant definitions in the `ch.entwine.weblounge.common.security.SystemRole` interface.

#### Guest
Every user on a site is a guest, no matter the authentication state. As soon as a session is created, the user is assigned the `weblounge:guest` role, basically equal to the anonymous role.

Note that as a result, the ownership of the `guest` role indicates that the user is not authenticated, and custom user provider implementations should refrain from adding this roles to users at all.

#### Editor
The editor is allowed to log into the Weblounge editing area, upload media assets, create and modifiy pages etc.

#### Publisher
A publisher can do what an editor is allowed to do. In addition, he is able to change the publishing state of an object, meaning he can publish and unpublish pages.

#### Siteadministrator
The site administrator has publishing rights and in addition can use all the provided functionality to manage a site, including the management of users, clearing the cache etc.

#### Systemadministrator
The system administrator is equal to the site administrator with the difference that this role can be used to log into every site that is hosted in a Weblounge instance.

## Securing code
Weblounge offers means of checking for security relevant conditions such as finding out if a user is logged in or whether that user owns a certain role:

### Accessing the current user
There are multiple ways of accessing the current user, depending on where in the code that access is needed. The easiest (and most common) place will probably be inside of an Action handler implementation, but knowing some OSGI tricks, the user can be accessed from everywhere.

#### Action Request Handler
An Action handler will implement to some degree the `ch.entwine.weblounge.common.site` interface, most probably by means of extending `ch.entwine.weblounge.common.impl.site.HTMLActionSupport`. Inside of the methods of this interface, access to the current request is given, and that request offers direct access to the request's user:

    @Override
    public void configure(WebloungeRequest request, WebloungeResponse response, RequestFlavor flavor) {
         User user = request.getUser(); 
         ...
    }

#### Custom service implementation
If you need access to the current user in a situation where the request is not available, there is still a well defined way of getting hold of the current user, which is by referencing the Security Service through the OSGi context. This however means getting hold of the OSGi context first, which is usually achieved by implementing the bundle or component activator. 

The security service can be looked up by using any means of service lookup, nameli a service tracker, Declarative Services or Blueprint Services. The sample code below is assuming declarative services with the following component registration:

    <?xml version="1.0" encoding="UTF-8"?>
    <scr:component xmlns:scr="http://www.osgi.org/xmlns/scr/v1.1.0"
      immediate="true" 
      name="MyComponent"> 
  
      <implementation class="com.mycompany.MyComponent" />

      <reference
        name="security" 
        interface="ch.entwine.weblounge.common.security.SecurityService"
        cardinality="1..1"
        policy="static"
        bind="setSecurityService" />

    </scr:component>
    
The security service will then be set by the OSGI Declarative Services implementation right on component activation and can from thereon be used in the code as follows:

    void doSecurely() {
      User user = SecurityService.getUser();
      if (SecurityUtils.userHasRole(SystemRole.PUBLISHER) {
        // do what needs to be done    
      } else {
        System.err.println("Cannot do securely: user " + user.getLogin() + " is not a publisher"); 
       }
    }

### Determining the authentication status
In order to determine wheter a user has logged into any account on the site or whether he is still the anonymous user that he was when he first visited, the following code will do that:

    User user = SecurityService.getUser();
    if (SecurityUtils.isAuthenticated(user)) {
       System.out.println("User " + user.getLogin() + " is authenticated");
    }

### Determining role ownership
In order to test whether a given user has a certain role, the easiest way of doing this is using the methods offered by the class `ch.entwine.weblonge.common.security.SecurityUtils`:

    import ch.entwine.weblonge.common.security.*;
    import ch.entwine.weblonge.common.request.*;
    import ch.entwine.weblounge.common.impl.security.*;
    
    public void sayHello(WebloungeRequest request, WebloungeResonse response) {
        User user = request.getUser();
        Role[] roles = SecurityUtils.getRoles(user);
        String title = null;
        if (SecurityUtils.userHasRole(user, SystemRole.SITE_ADMINISTRATOR)) {
            title = "master";
        } else {
            title = "padewan";
        } 
        response.getOut().println("<h1>Hello " + title + " " + user.toString());
    }    

Note that instead of providing a constant such as `SystemRole.SITE_ADMINISTRATOR`, a custom role definition can be provided:

    SecurityUtils.userHasRole(user, new RoleImpl("starwars", "darksidemember"))

or even

    SecurityUtils.userHasRole(user, "starwars:darksidemember")

In order to conduct a more thorough analysis of a user's role, having access to all of them may be required. This is easily achieved by calling

    Role[] roles = SecurityUtils.getRoles(user);

## Securing page content
Weblounge's rendering engine is based on Java Server Pages, which offer the concept of tag libraries as one way of injecting code into a page. As a consequence, some code snippets from the above section have been turned into a JSP Tag Library that will show JSP content based on authentication status and roles.

### if(not)authenticated

TODO

### if(not)role

TODO