Weblounge is ready to be used in scenarios where load balancing is a goal. 

### Load Balancing Overview

Load balancers are installed in order to distribute the load evenly amongst a potentially varying number of Weblounge instances. They can usually be configured to distribute requests to a larger number of backend instances. 

In order to start using a load balancer with a Weblounge installation, the site's DNS names need to be configured to the load balancer IP address, so every request is going through the load balancer first and can be dispatched to a backend Weblounge instance.

Here is an example from the Amazon Web Services load balancer setup with two Weblounge instances called "Obelix" and "Majestix" (with Obelix being out of service):

[[images/loadbalancer-instances.png]]

### Weblounge Health Check

The load balancer requires a way to check if a certain instance is still able to answer requests, which is why a load balancer is a great way to implement failover. Weblounge offers a health check URL at `/weblounge-health`, which will return status code `OK` (200) if the instance is ready to serve requests and status code `CONFLICT` (419) if at least one site is marked as offline in Weblounge.

    $> curl -I -X GET http://<server url>/weblounge-health
    HTTP/1.1 200 OK
    Date: Wed, 28 Nov 2012 20:18:28 GMT
    Server: Jetty(6.1.x)
    Content-Length: 0
    Content-Type: text/plain; charset=UTF-8 

Note that a site is marked as offline if the site's bundle is loaded in Weblounge (see the list of bundles in (the Apache Felix Webconsole)[Operations]) and is in one of three states:

* starting
* stopping
* disabled by configuration in site.xml

On the load balancer side, the health check configuration needs to match your hosting setup (see below) and the Weblounge health check implementation:

[[images/loadbalancer-healthcheck.png]]

### Weblounge Instance Name

As soon as multiple instances of Weblounge are serving requests, there may be the need to know which of the instances served a particular request. Weblounge supports this use case by sending an `X-Weblounge-Instance` header back with each response:

    $> curl -I -X GET http://<server url>/
    HTTP/1.1 200 OK
    ...
    X-Weblounge-Instance: Majestix
    ...

The value of the `X-Weblounge-Instance` header can be configured in etc/config.properties:

    ch.entwine.weblounge.name=Majestix

If it that key is not specified or set to a blank value, no header is sent.

### Sessions

In its current implementation, Weblounge does not support distributed editing, meaning that editing needs to happen on one and the same instance. For this scenario, most load balancers allow for the configuration of so called 'sticky sessions', which will make sure that once a session has been created for a client on one of the backend machines, this client's requests will always be routed to that same instance.

[[images/loadbalancer-stickiness.png]]

## Apache Httpd load balancer configuration

In order to make Weblounge work behind an Apache HTTPd server, it is obviously mandatory that the health check can get through to Weblounge, and it is important to note that the load balancer may not be using one of the server names that are defined in Apache and that are routed to Weblounge in virtual host setups.

It is therefore a good practice to define a default host that will be taking those requests, otherwise a `404 FORBIDDEN` will be Apache's answer, showing the instance as "out of service".

### Apache Httpd virtual host Setup

Below is a sample virtual host definition that will forward health checks to Weblounge:

    $> cat /etc/httpd/vhosts.d/00_default.conf 
    <VirtualHost _default_:80>

        # Server admin    
        ServerAdmin webmsater@swissunihockey.ch
    
        # Logs
        ErrorLog /var/log/httpd/vhosts/default/error_log
        CustomLog /var/log/httpd/vhosts/default/access_log combined
        CustomLog /var/log/httpd/access_log combined
    
       # Forward the healchcheck to /weblounge-health to Felix
       ProxyRequests Off
       ProxyPreserveHost On
       ProxyPass /weblounge-health http://127.0.0.1:8080/weblounge-health
       ProxyPassReverse /weblounge-health http://127.0.0.1:8080/weblounge-health

    </VirtualHost>

Note that this setup is a sample only and may look differently depending on your environment or needs around safety.