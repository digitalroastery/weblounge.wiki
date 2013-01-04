# How to use Data Sources

If you have been follwing the documentation on [how to register data sources in Weblounge](Registering-Data-Sources), then a data source is already available as a service of type `javax.sql.DataSource` with a service property of `osgi.jndi.service.name=<name>`. Let's assume that the datasource was registered under the name `jdbc/mysite`.

This document will demonstrate how to reference the data source and make it available to a Weblounge Site.

## Registering JPA entities and persistence units

### Create the entities

In the java source folder, implement your JPA entities such as the following:

    package ch.entwine.weblounge.mysite.model;
    
    import javax.persistence.*;
    
    @Entity()
    @Table(name = "entities")
    public class MyJPAEntity {
      ...
      @Id
      @GeneratedValue(strategy = GenerationType.IDENTITY)
      @Column(name = "id", unique = true)
      protected int id;
      ...
      MyEntity() {
        // OpenJPA requires a no-args constructor
      }
    }

Use the available JPA documentation to properly annotate your entities. Section 13, "Mapping Metadata" of the [OpenJPA documentation](http://openjpa.apache.org/builds/2.2.1/apache-openjpa/docs/main.html) will make for a decent starting point.

### Register the entity as a persistence unit

the JPA entity now needs to be registered as a persistence unit, thereby tying the entity to a specific datasource, identified by the matching `osgi.jndi.service.name` property "jdbc/mysite". To do this, a persistence unit definition is created in `/src/main/resources/META-INF/persistence.xml` similar to the following example:

    <?xml version="1.0" encoding="UTF-8"?>
    <persistence xmlns="http://java.sun.com/xml/ns/persistence"
      xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" version="1.0">
    
      <persistence-unit name="mysite" transaction-type="JTA">
        <provider>org.apache.openjpa.persistence.PersistenceProviderImpl</provider>
        <jta-data-source>osgi:service/javax.sql.DataSource/(osgi.jndi.service.name=jdbc/mysite)</jta-data-source>
        <class>ch.entwine.weblounge.mysite.model.MyJPAEntity</class>
        <class>ch.entwine.weblounge.mysite.model.MyOtherJPAEntity</class>
        ...
        <exclude-unlisted-classes>true</exclude-unlisted-classes>
        <properties>
            <property name="openjpa.jdbc.SynchronizeMappings" value="buildSchema(ForeignKeys=true)"/>
        </properties>
      </persistence-unit>
    
    </persistence>

This declaration will make Blueprint instantiate an `EntityManager` with the unit name `mysite` and connect it to the datasource identified through the osgi.jndi.service.name "jdbc/mysite".

The property `openjpa.jdbc.SynchronizeMappings` will create all necessary database objects for you. Note however that optimizing indices need to be created manually.

### Register the persistence unit

In order for the persistence unit to be activated and associated with the data source, it needs to be listed inside of the `<Meta-Persistence>` section of the Maven Bundle Plugin configuration:

    <plugin>
      <groupId>org.apache.felix</groupId>
      <artifactId>maven-bundle-plugin</artifactId>
      <configuration>
        <instructions>
          ...
          <Meta-Persistence>
            META-INF/persistence.xml
          </Meta-Persistence>
          ...
        </instructions>
      </configuration>
    </plugin>

### Import required packages

In order for the Blueprint deployer to be able to reference and/or instantiate all relevant classes, their import statements need to be added to the project pom:

    <plugin>
      <groupId>org.apache.felix</groupId>
      <artifactId>maven-bundle-plugin</artifactId>
      <configuration>
        <instructions>
          ...
          <Import-Package>
            ...
            javax.persistence,
            org.osgi.service.blueprint,
            org.osgi.service.component,
            ...
          </Import-Package>
          ...
      </configuration>
    </plugin>

Note that there is no import of type `org.postgresql.ds` or similar, that would require a specific driver to be available. Since the datasource is defined outside of the site bundle, the actual datasource implementation is completely transparent to the site bundle.

### Turn on enhancement of OpenJpa entities

The JPA specification defines some level of monitoring of JPA entities, and OpenJPA requires either build time or runtime enhancements (bytecode engineering) of the JPA entities in order to implement that monitoring. Add the following snippet to the `<build>` section of the project's POM:

    <plugin>
      <groupId>org.apache.openjpa</groupId>
      <artifactId>openjpa-maven-plugin</artifactId>
      <version>2.2.0</version>
      <configuration>
        <includes>
          **/*JPA*.class,
        </includes>
        <addDefaultConstructor>true</addDefaultConstructor>
        <enforcePropertyRestrictions>true</enforcePropertyRestrictions>
      </configuration>
      <executions>
        <execution>
          <id>enhancer</id>
          <phase>process-classes</phase>
          <goals>
            <goal>enhance</goal>
          </goals>
        </execution>
      </executions>
      <dependencies>
        <dependency>
          <groupId>org.apache.openjpa</groupId>
          <artifactId>openjpa</artifactId>
          <!-- set the version to be the same as the level in your runtime -->
          <version>2.2.0</version>
        </dependency>
      </dependencies>
    </plugin>

During maven execution, you will see messages from the tool indicating that the entities are being enhanced at build time:

    [INFO] --- openjpa-maven-plugin:2.2.0:enhance (enhancer) @ mysite ---
    63  mysite  INFO   [main] openjpa.Tool - Enhancer running on type "class ch.entwine.weblounge.mysite.model.MyJPAEntity".

If you would like to know more about enhancement of JPA entities, head over to the [OpenJPA web page](http://openjpa.apache.org/entity-enhancement.html).

## Referencing the Entities from the site

By now, the data source is registered as a service and the Blueprint deployer will have created an `EntityManager` that is able to persist the entities in the data source. The last step is to gain access to the entity manager and start using it.

In order to provide the persistence layer to the site itself or enclosed modules, a persistence manager as well as a custom site implementation is created that uses Declarative Services to reference the entity manager that is created by the Blueprint Deployer. 

### Implement and register the persistence manager

First, the persistence manager's api is defined, because Blueprint requires an interface to be present by list the business methods that the persistence layer offers:

    package ch.entwine.weblounge.mysite;
    
    public interface MySitePersistence {
    
      public void addEntity(MyEntity e);
    
    }

Then add the actual implementation. Make sure to include a method to allow the Blueprint deployer to set the `EntityManager` that is created based on the data source:

    package ch.entwine.weblounge.mysite;

    import javax.persistence.EntityManager;
    
    public class MySitePersistenceImpl implements MySitePersistence {
    
      /** JPA entity manager */
      private EntityManager entityManager = null;

      /**
       * Means for the Blueprint container to sets the entity manager.
       *
       * @param em the entity manager
       */
      public void setEntityManager(EntityManager em) {
          this.entityManager = em;
      }

      /**
       * Stores the entity in the database.
       *
       * @param e the entity to persist
       */
      public void addEntity(MyEntity e) {
          entityManager.persist(e);
      }

    }

Lastly, Blueprint is asked to turn the persistence manager implementation into an OSGi service and register it, at the same time injecting the persistence manager, configured with a proper jpa context and transaction manager.

Create src/main/resources/OSGI-INF/blueprint/mysite-ds.xml with the following contents:

    <?xml version="1.0" encoding="UTF-8"?>
    <blueprint default-activation="eager"
      xmlns="http://www.osgi.org/xmlns/blueprint/v1.0.0"
      xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
      xmlns:jpa="http://aries.apache.org/xmlns/jpa/v1.0.0"
      xmlns:tx="http://aries.apache.org/xmlns/transactions/v1.0.0">

      <bean id="zfvPersistence" class="ch.entwine.weblounge.mysite.MySitePersistenceImpl">
        <jpa:context property="entityManager" unitname="mysite" />
        <tx:transaction method="*" value="Required" />
      </bean>

      <service ref="zfvPersistence" interface="ch.digitalcafe.weblounge.zfv.ZFVPersistence" />
  
    </blueprint>

### Create hooks into the site

To do this, create a class that extends `ch.entwine.weblounge.common.impl.site.SiteImpl`:

    package ch.entwine.weblounge.mysite;
    
    import ch.entwine.weblounge.common.impl.site.SiteImpl;
    import javax.persistence.EntityManager;
    
    public class MySite extends SiteImpl {

      /** JPA entity manager */
      private EntityManager entityManager = null;

      /**
       * Returns the site's entity manager.
       * @return the entity manager
       */
      public EntityManager getEntityManager() {
          return entityManager;
      }
      
      /**
       * Sets the site's entity manager.
       * @param em the entity manager
       */
      public void setEntityManager(EntityManager em) {
          this.entityManager = em;
      }

      /**
       * Stores the entity in the database.
       * @param e the entity to persist
       */
      public void addEntity(MyEntity e) {
          entityManager.persist(e);
      }

      ...    

    }

### Register the site implementation

By default, Weblounge will use `ch.entwine.weblounge.common.impl.site.SiteImpl` when a site implementation is needed. To change this, open the site descriptor `src/main/resources/site/site.xml` and add the following `<class>` entry:

    <site id="mysite" xmlns="http://www.entwinemedia.com/weblounge/3.0/site" ... >
      ...
      <class>ch.entwine.weblounge.mysite.MySite</class>
      <name>My Site</name>
      ...
    </site>

### Create a custom site activator

The site activator is the glue that connects the Weblounge site with the OSGi environment. Therefore, this is also the place to collect service references that are needed by the site.

The easiest way of implementing a site activator is to extend the existing implementation at `ch.entwine.weblounge.common.impl.site.SiteActivator` and use the methods `afterActivation()` and `beforeInactivation()` to wire the site and the services.

In the example, the site activator `MySiteActivator` looks like follows:

    package ch.entwine.weblounge.mysite;

    import ch.entwine.weblounge.common.impl.site.SiteActivator;
    import ch.entwine.weblounge.common.site.Site;

    import org.osgi.service.component.ComponentContext;

    import javax.persistence.EntityManager;
    import javax.persistence.EntityManagerFactory;
    import javax.sql.DataSource;

    /**
     * Activates the site.
     */
    public class MySiteActivator extends SiteActivator {

      /** JPA entity manager */
      private EntityManager em = null;

      /** JPA entity manager factory */
      private EntityManagerFactory emf = null;

      /**
       * {@inheritDoc}
       * 
       * @see ch.entwine.weblounge.common.impl.site.SiteActivator#afterActivation(Site,ComponentContext)
       */
      @Override
      protected void afterActivation(Site site, ComponentContext context)
          throws Exception {
        super.afterActivation(site, context);
        try {
          em = emf.createEntityManager();
          ((MySite) site).setEntityManager(em);
        } catch (Throwable t) {
          logger.error("Error creating entity manager: {}", t.getMessage());
        }
      }

      /**
       * {@inheritDoc}
       * 
       * @see ch.entwine.weblounge.common.impl.site.SiteActivator#beforeInactivation(Site,ComponentContext)
       */
      @Override
      protected void beforeInactivation(Site site, ComponentContext context) {
        super.beforeInactivation(site, context);
        if (em != null) {
          em.close();
        }
      }

      /**
       * OSGi callback to set JPA data source to use inside this site.
       * 
       * @param ds
       *          the data source
       */
      public void setDataSource(DataSource ds) {
         // just an example, we don't use the data source.
      }

      /**
       * OSGi callback to set the JPA entity manager factory for the site's
       * database entities.
       * 
       * @param emf
       *          the entity manager factory
       */
      public void setEntityManagerFactory(EntityManagerFactory emf) {
        this.emf = emf;
      }

    }

### Register the site activator

The site itself is loaded by a site activator which is usually registered using Declarative Services. Find the correct component registration in `OSGI-INF` and change it to register the custom activator. Note the markup to reference the entity manager as well as the corresponding data source (remove whichever is not needed):

    <?xml version="1.0" encoding="UTF-8"?>
    <scr:component xmlns:scr="http://www.osgi.org/xmlns/scr/v1.1.0"
      immediate="true"
      activate="activate"
      deactivate="deactivate"
      name="My Site">
    
      <implementation class="ch.entwine.weblounge.mysite.MySiteActivator" />
      <property name="service.description" value="My Site" />
    
      <reference name="ds" interface="javax.sql.DataSource" cardinality="1..1" policy="static" target="(osgi.jndi.service.name=jdbc/weblounge)" bind="setDataSource" />
      <reference name="emf" interface="javax.persistence.EntityManagerFactory" cardinality="1..1" policy="static" target="(osgi.unit.name=weblounge)" bind="setEntityManagerFactory" />
    
    </scr:component>

Make sure to add the `activate="activate"` and `deactivate="deactivate"` as part of the component registration, even if your custom site activator does not implement activate() and deactivate(). The super implementation `ch.entwine.weblounge.common.impl.site.SiteActivator` does and relies on these two methods being called.