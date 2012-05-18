Although actions can be used to return any kind of content to the client, Weblounge currently knows about three first class action types which it provides support for in terms of base implementations. The `XMLActionSupport` is one of these implementations that facilitates creating XML content by providing specific callbacks and helper methods.

# The Request Lifecycle

When an XML action is used to process a request, these are the methods that are being called in order:

* configure()
* startResponse()
* startXML()

Upon arrival of a client request to the url where a particulat action is mounted, Weblounge will call the above methods on the action, giving the implementation a chance to influence what kind of content ends up in the various content areas of the page.

# Implementation Guidelines

The easiest way to implement an XMLAction is by extending the class `XMLActionSupport`. Depending on what your implementation needs to achieve, it is usually sufficient to overwrite the method `startXML()` in order to send XML data back to the client.

The default implementation of the `startResponse()` methods is to set the content type to `text/xml;charset=utf-8`. Therefore, if you choose to overwrite this method, be sure to include the super implementation or set the content type yourself.

### A word on pooling and cleanup

it is important to know that actions are pooled. This means a few things: 

* First of all, any action *must* provide a no-argument public constructor. 

* Second, action implementations are thread-safe, which means that you can assume that your member variables are not being touched by other threads while your action is processing a request. However, this also means that you need to clean up after processing is done.

If you are interested in the pooling activities of your action, you are free to overwrite the methods `activate()` and `passivate()`, **as long as you are calling the super implementation**. These two methods will be called when the action is taken out of the pool or when it is put back there.

## configure(request, response, flavor)

This is the place where actions should analyze the request and make sure everything is in place to return the requested content to the client. This usually includes looking at and validating request parameters, opening connections to databases etc.

A typical implementation could look like this:

    String greeting = null;
    try {
      greeting = ActionSupport.getRequiredParameter("greeting");
    } catch (IllegalStateException e) {
      int status = HttpServletResponse.SC_BAD_REQUEST;
      throw new ActionException(status, "Required 'greeting' was not found");
    }

If the action is not able to serve the request, it should throw an ActionException, upon which Weblounge will stop processing the request and return the status code (500 by default) to the client.

## startResponse(request, response)

Overwriting this method allows you to send response headers to the client. The default implementation sets the `Content-Type` header to `text/xml;charset=utf-8`, so make sure to either set this header yourself when overwriting this method or to include the super implementation (prior to writing data to the response).

Implementations need to return one of two integer values, which directs the action handler on how to proceed with this request:

* `EVAL_REQUEST` to have the action handler process the request as usual by calling `startXML()` next.

* `SKIP_REQUEST` to tell the action handler that there is no need for further callbacks. This should be returned when all of the content has already been sent to the client.

An example of an action setting a cookie and then continuing as usual:

    response.addHeader("Set-Cookie", "greeting=hello");
    return EVAL_REQUEST;

While another implementation could choose to return the whole document at once:

    OutputStream os = response.getOutputSream();
    os.println("<greeting>Hello world!</greeting>");
    return SKIP_REQUEST;

## startXML(request, response)

Here, implementors should create the xml content and send it back to the client.

The following example creates an xml document (in a rather manual way) and writes it to the response by using the protected predefined method `returnXML()`:

    try {
      DocumentBuilderFactory factory = DocumentBuilderFactory.newInstance();
      DocumentBuilder docBuilder = factory.newDocumentBuilder();
      Document doc = docBuilder.newDocument();
      Element root = doc.createElement("greeting");
      doc.appendChild(root);
      root.appendChild(doc.createTextNode(greeting.getValue()));
      returnXML(doc);
    } catch (Exception e) {
      throw new ActionException("Unable to create and send xml response", e);
    }

## Examples

A working example of an XMLAction can be found in the test site module `weblounge-test` or in the [git repository](http://github.com/entwinemedia/weblounge/), class [GreeterXMLAction](http://github.com/entwinemedia/weblounge/blob/master/modules/weblounge-test/src/main/java/ch/entwine/weblounge/test/site/GreeterXMLAction.java).