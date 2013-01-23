# Configuring Apache Httpd

There is plenty of documentation available on how to set up Apache HTTPd with support for HTTPS. Enabling Apache as a frontend to Weblounge is achieved by installing an SSL certificate and properly configuring HTTPS using these certificates, as well as enabling request forwarding with a little twist, as detailed in the two sections below:

## Enabling support for SSL

Again, enough has been written on this topic so it should be easy enough to find documentation on how to do this on your platform. Using the search engine of your choice, look for "Apache Httpd" and "mod_ssl" to get started. It eventually comes down to installing [mod_ssl](http://httpd.apache.org/docs/2.2/mod/mod_ssl.html), creating a certificate request, having that request be signed by a certification authority (or create a self-signed certificate) and adding the certificate, the private key used to create it as well as the signer's root certificate into the proper locations in the Apache HTTPd configuration file.

Then, after some tweaking and testing, Apache will be listening on port 443, which is used for `https://` urls. For the rest of this document, we assume that a virtual host is being used to gather the requests for Weblounge under the url http(s)://weblounge.mycompany.com.

## Configuring request forwarding

If you have been following the setup documentation on this wiki, Weblounge is running on port 8080 and is accepting HTTP requests on that port. This can be verified by logging into the machine and using a text-based browser such as [lynx](http://lynx.isc.org) to connect from the command line to http://localhost:8080, [curl](http://curl.haxx.se) and [wget](http://www.gnu.org/software/wget) will do the trick as well.

### Using mod_proxy to forward requests

In order to connect Apache HTTPd and Weblounge, [mod_proxy](http://httpd.apache.org/docs/2.2/mod/mod_proxy.html) is used to forward the requests from Apache to Weblounge. Assuming that the HTTPd virtual host configuration is in /etc/httpd/conf.d/weblounge-ssl.conf, this file is where the proxy directives need to be placed:

    <VirtualHost weblounge.mycompany.com:443>
    
      ...
    
      # Pass requests on to Weblounge
      ProxyRequests Off
      ProxyPreserveHost On
      ProxyPass / http://127.0.0.1:8080/
      ProxyPassReverse / http://127.0.0.1:8080/
    
    </VirtualHost>

While mod_proxy offers a directive (ProxyPreserveHost) to preserve the original hostname (weblounge.mycompany.com) and pass that on to Weblounge, it won't preserve the request scheme, which means that Weblounge will think it is serving http://weblounge.mycompany.com instead of the actual https://weblounge.mycompany.com. This is likely to result in erroneous redirects that are sending the client back to http, especially if a Weblounge action uses the servlet api's method `HttpServletResponse.sendRedirect(url)`.

### Indicating HTTPS to Weblounge

This can be fixed by kicking a request filter that has been implemented for this scenario, and that will make sure Weblounge knows that it is in reality service content over HTTPS. Just add the following line to the Apache HTTPd virtual host configuration, right above the Proxy configuration:

    # Tell Weblounge that it is running behind an HTTPS proxy
    Header set X-Forwarded-SSL "on"
    
    # Pass requests on to Weblounge
    ProxyRequests Off
    ProxyPreserveHost On
    ProxyPass / http://127.0.0.1:8080/
    ProxyPassReverse / http://127.0.0.1:8080/

This directive will send the X-Forwarded-SSL header to Weblounge with every request, which is being picked up by the aforementioned request filter, which in turn makes sure redirects are created using the HTTPS schem rather than HTTP.