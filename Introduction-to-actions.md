# Actions

Actions are the preferred way of adding pieces of functionality to Weblounge and mount them to a url inside your site. Being implementations of the `Action` interface and residing in your site bundle, implementing an action gives you access to all of the Weblounge apis, so you are able to implement full blown applications and expose them through your site.

## Content Type

Actions will usually return some kind of content to the user, therefore Weblounge provides three different base implementations that are especially tailored to producing HTML, XML or JSON content. There is also a general base implementation that can eysily be extended to produce any other kind of output such as PDF (see [XML action](#xmlaction) or [JSON action](#jsonaction) below).

## Url mapping

As one and the same action implementation can generally return multiple flavors of the same content (e. g. HTML and XML) by calling `addFlavor(RequestFlavor)` with the respective flavors, the question arises as to how the action implementation should determine what kind of content to produce.

Fortunately, the `configure()` method is passed the requested output flavor in the form of the parameter `flavor`, in addition to the right callbacks being used, while the flavor itself is gathered from the url. Given that the action is mounted to `/myaction/`, there are several ways to tell it to produce a certain kind of content:

### Selecting the flavor by extension

Adding `index.<flavor>` as in `/myaction/index.xml` will tell the action to produce XML output.

### Selecting the flavor by path

Adding `/<flavor>` as in `/myaction/xml` will tell the action to produce XML output.

<a name="htmlaction"></a>
# HTML Action

HTML actions take over the task of adding pieces of content to the various areas of an HTML page. Starting with the `<head>` section where the action may decide to add headers such as includes, meta tags etc, content can be added to specially marked areas in the page template called *composer*.

The content of composes can either come from a stored page, an action or a mixture of the two. One of these composers is usually marked as the main content areas on the page and is called the "stage". Inside a composers, Weblounge uses elements called *pagelet* to render pieces of data such as titles, paragraphs, images as well as more complex content.

By either implementing the `HTMLAction` interface or extending the base class `HTMLActionSupport`, action developers are provided with a specialized set of callbacks that allows them to easily add content to the various areas of an HTML page. See [HTML Actions](HTML Actions) for details on how to implement an HTML action.

<a name="xmlaction"></a>
# XML Action

By either implementing the `HTMLAction` interface or extending the base class `XMLActionSupport`, action developers are provided with a specialized set of callbacks and utility functions that allows them to easily create XML documents and send them to the client. 

See [XML Actions](XML Actions) for details on how to implement an XML action.

<a name="jsonaction"></a>
# JSON Action

By either implementing the `JSONAction` interface or extending the base class `JSONActionSupport`, action developers are provided with a specialized set of callbacks and utility functions that allows them to easily create JSON documents and send them to the client. 

See [JSON Actions](JSON Actions) for details on how to implement an JSON action.