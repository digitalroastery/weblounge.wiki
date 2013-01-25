# How to register a Data Source

Weblounge comes with out of the box [OpenJPA](http://openjpa.apache.org) support. This means that database persistence as defined by the [Java Persistence API](http://www.oracle.com/technetwork/java/javaee/tech/persistence-jsp-140049.html) may be used in Weblounge sites.

One of the great things about JPA and OSGi is that it is fairly easy to use different data sources for different persistence units. Together, [JPA](http://www.oracle.com/technetwork/java/javaee/tech/persistence-jsp-140049.html), [OSGi](http://www.osgi.org), [File Install](http://felix.apache.org/site/apache-felix-file-install.html) and [Aries JPA Blueprint Services implementation](http://aries.apache.org/modules/jpaproject.html) create a perfect mix for an easy, yet powerful persistence layer management.

The following document describes in detail how a database can be set up and registered with the site.

## Driver

In order to connect to a database server, an OSGi compatible jdbc driver is needed, which means that the JDBC driver needs to register an `org.osgi.service.jdbc.DataSourceFactory` in the OSGi service registry.

### Default H2

As a convenience, Weblounge comes with an [H2](http://www.h2database.com) database driver that will create a local database upon startup. That default database is configured in `/etc/datasource/weblounge-ds.xml` and will put its files into `work/h2`.

### Additional drivers

A couple of suitably packaged drivers can be found as part of the [Apache Gemini](http://www.eclipse.org/gemini/) project. In addition, the [Pax JDBC](http://team.ops4j.org/wiki/display/PAXJDBC/Pax+JDBC) project is offering OSGi enablers for existing JDBC drivers, meaning that you are able to deploy a non-OSGi JDBC driver and add the Pax JDBC driver adapters to register these drivers as datasources.

A best practice is to put the drivers into `lib/local`, and add corresponding entries to `etc/system.properties` at start level 4.

## Blueprint Data Source registration

The next step is the registration of the data source. The data source defines the database server to connect to, the database on that server and the login credentials. Most importantly, an identifier is defined that can later be used to look up the data source.

For the registration itself, [OSGi Blueprint Services](http://wiki.osgi.org/wiki/Blueprint) are used, as they define a declarative way of service instantiation and dependendency injection.

Following is an example Blueprint data source definition, that is defining a PostgreSQL based data source which is published using the `osgi.jndi.service.name` of `jdbc/weblounge`

    <?xml version="1.0" encoding="UTF-8"?>
    <blueprint xmlns="http://www.osgi.org/xmlns/blueprint/v1.0.0">

      <bean id="webloungeDS" class="org.postgresql.ds.PGSimpleDataSource">
        <property name="databaseName" value="weblounge" />
        <property name="serverName" value="localhost"/>
        <property name="user" value="admin"/>
        <property name="password" value="weblounge"/>
      </bean>

      <service interface="javax.sql.DataSource" ref="webloungeDS">
        <service-properties>
          <entry key="osgi.jndi.service.name" value="jdbc/weblounge" />
        </service-properties>
      </service>
  
    </blueprint>

When using a MySQL based datasource, replace the `class` attribute in the sample above with `com.mysql.jdbc.jdbc2.optional.MysqlDataSource`.

Once this data source has been loaded into Weblounge, it will be available as an OSGi service as a `javax.sql.DataSource` with a service property of `(osgi.jndi.service.name=jdbc/weblounge)`.

There are two ways of deploying the Blueprint Service definition to Weblounge: Either drop it into `etc/datasource` or include it with the site directly. The data source can be found in the "Services" section of the [Apache Felix Web Console]() at `/system/console/services`.

### Method 1: drop service definition into etc/datasource

In `etc/load` there is an [Apache Felix File Install](http://felix.apache.org/site/apache-felix-file-install.html) configuration set to monitor `etc/datasource` for Blueprint datasource definition files.

Once the datasource definition has been put there (let's assume the file is called `weblounge-ds.xml`) and Weblounge is started, running `> lb` from the command prompt should list the file amongst the bundles with a state of `Active`:

    > lb
      ..
      113|Active     |    5|weblounge-ds.xml (0.0.0)

The great advantage of this approach over the one discussed below is that different data sources may be used in different environment such as development, staging or producation, still providing the data source to its clients in a transparent way under one and the same data source name ("jdbc/weblounge" in the example). Thanks to File Install and it's polling interval, the data source can even be hot swapped at runtime.

### Method 2: load from site's OSGI-INF/blueprint

The Blueprint Service deployer will scan every bundle for blueprint service definitions inside of `OSGI-INF/blueprint`, which means that the above definition can be placed into `src/main/resources/OSGI-INF/blueprint/weblounge-ds.xml`, from where it will be picked up as soon as the bundle is activated.

Note that data sources that are registered this way will only be available if the bundle is active. The approach also has the downside of not being able to swap data sources without recompiling the bundle.

## Using the Data Source

Now that the data source is properly registered in the system, the [following page](Using%20Data%20Sources) shows how to used it.