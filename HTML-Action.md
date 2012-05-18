HTML actions take over the task of adding pieces of content to the various areas of an HTML page. Starting with the `<head>` section where the action may decide to add headers such as includes, meta tags etc, content can be added to specially marked areas in the page template called *composer*.

The content of composers in the page template can either come from a stored page, an action or a mixture of the two. One of these composers is usually marked as the main content areas on the page and is called the "stage". Inside a composers, Weblounge uses elements called *pagelet* to render pieces of data such as titles, paragraphs, images as well as more complex content.

# The Request Lifecycle

This design defines the api of the HTMLAction as well as the lifecycle of this kind of action:

* configure()
* startResponse()
* startHeader()
* startStage()
* startComposer()
* startPagelet()

Upon arrival of a client request to the url where a particulat action is mounted, Weblounge will call the above methods on the action, giving the implementation a chance to influence what kind of content ends up in the various content areas of the page.

# Implementation Guidelines

The easiest way to implement an HTMLAction is by extending the class `HTMLActionSupport`. Depending on what your implementation needs to achieve, it is usually sufficient to overwrite the method `startStage()` in order to add content to the main rendering area. 

The default implementation of the `startXYZ()` methods is to return the content that has been defined by the underlying page, which means that calling the action without overwriting any of the predefined implementations will lead to the same result as if you had called the associated page directly.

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

If the action is not able to serve the request, it should throw an ActionException, upon which Weblounge will stop processing the request and return a status code (500 by default) to the client.

## startResponse(request, response)

Overwriting this method is your one and only chance to a) send response headers to the client and b) render *all* of the content yourself (although this will usually not be the preferred choice). The default implementation sets the `Content-Type` header to `text/html;charset=utf-8`, so make sure to either set this header yourself when overwriting this method or to include the super implementation (prior to writing data to the response).

Implementations need to return one of two integer values, which directs the action handler on how to proceed with this request:

* `EVAL_REQUEST` to have the action handler process the request as usual by calling the rest of the startXYZ() methods as well. This option should be taken when the action handler wants to add more content in one of the other callbacks (e. g. startStage()).

* `SKIP_REQUEST` to tell the action handler that there is no need for further callbacks. This should be returned when all of the content has already been sent to the client and the action doesn't want to act on any of the other callbacks.

An example of an action setting a cookie and then continuing as usual:

    response.addHeader("Set-Cookie", "greeting=hello");
    return EVAL_REQUEST;

While another implementation could choose to return the whole document at once:

    OutputStream os = response.getOutputSream();
    os.println("<html><head/><body><h1>Hello world!</h1></body></html>");
    return SKIP_REQUEST;

## startHeader(request, response)

This callback asks the action to write HTML head elements to the response, such as `<title>`, `<link>`, `<script>` etc.

Even though these head elements can be written to the response directly, the `HTMLAction` implementation provides easy means of adding head elements by calling `addHeader()`:

    addHeader(new ScriptImpl("http://www.superscripts.com/script.js"));
    super.startHeader(request, response);

Implementations need to return one of two integer values, which directs the action handler on how to proceed with this request:

* `EVAL_HEADERS` to have the template add the registered head elements.

* `SKIP_HEADERS` to tell the template that there is no need to add further head elements. This should be returned when all of the headers have already been sent to the client.

**Note:** This callback is only executed if the designer of the page template added the `<webl:header>` to the head section of that template.

## startStage(request, response, stage)

This callback is a special version of `startComposer()` and is only executed if the template designer configured one of the page composers to be the *stage*. The reason for having a stage is that in many cases, actions will want to add output to the main content area of the page, while leaving other areas (composers) as they are defined by the template or the underlying page.

As with startComposer(), this method must return one of two possible values:

* `EVAL_COMPOSER` to have the action handler process the request as usual by calling startPagelet() for every pagelet that is located inside the composer. This option should be taken when the action handler wants to add either skip or replace certain pagelets or add more content any of them.

* `SKIP_COMPOSER` to tell the action handler that there is no need to process the pagelets, which means that the content provided by the underlying page will not be added to the composer.

**Note:** This callback is only executed if the designer of the page template added a `<webl:composer>` to the template *and* referenced this composer in the `<stage>` element of the site's template definition.

## startComposer(request, response, composer)

This callback is executed for every composer of the page template, with the exception of the *stage*, which may or may not have been defined in the page template (see `startStage()`). Common implementations may want to replace the content of a composer by either including a `Renderer` as defined by a module or writing HTML to the response directly.

This method must return one of two possible values:

* `EVAL_COMPOSER` to have the action handler process the request as usual by calling startPagelet() for every pagelet that is located inside the composer. This option should be taken when the action handler wants to add either skip or replace certain pagelets or add more content any of them.

* `SKIP_COMPOSER` to tell the action handler that there is no need to process the pagelets, which means that the content provided by the underlying page will not be added to the composer.

The following example will write to the response directly, then include a pagelet with id greeting and finally skip the regular content of the composer: 

    OutputStream os = response.getOutputStream();
    os.println("<h1>This is my included greeting:</h1>");
    include(request, response, "greeting");
    return SKIP_COMPOSER;

**Note:** This callback is only executed if the designer of the page template added a `<webl:composer>` to the template.

## startPagelet(request, response, pagelet)

This method is called for every `Pagelet` of a composer. Pagelets define the actual content of a page and are usually elements such as titles, paragraphs, images and the like. This callback is a great place to dynamically modify a pagelet's data, skip certain content based on constraints such as the curren user etc.

This method must return one of two possible values:

* `EVAL_PAGELET` to have the action handler render the pagelet.

* `SKIP_PAGELET` to tell the action handler that there is no need to render this pagelets, which means that the action either wants to skip the pagelet or handle rendering itself.

The following example skips the pagelet if the current user's login starts with an `a`, returns the pagelet for those starting with `b` through `y` and replaces the pagelet with special content when the login name starts with a `z`:

    String login = request.getLogin();
    if (login.startsWith("a")) {
      return SKIP_PAGELET;
    } else if (login.startsWith("z")) {
      include(request, response, "z-users");
      return SKIP_PAGELET;
    }
    return EVAL_PAGELET;

## Examples

A working example of an HTMLAction can be found in the test site module `weblounge-test` or in the [git repository](http://github.com/entwinemedia/weblounge/), class [GreeterHTMLAction](http://github.com/entwinemedia/weblounge/blob/master/modules/weblounge-test/src/main/java/ch/entwine/weblounge/test/site/GreeterHTMLAction.java).