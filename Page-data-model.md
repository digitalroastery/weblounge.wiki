# Page data model

In most sites, pages are the widest used resource type. As all resources they are build by a header and a body.

## Header

Beside the generic properties each resource type "inherits", a page has the following additional information in its header:

* Template to render this page with
* 

## Body


### Composer

A composer is the container for the data of a page. Beside other areas of a page which may be static and given by the page template, composers are the areas of a page which are in fact "composable". Each page must have at least one composer but it may have as many as necessary.

Each composer on a site must be unique by its identifier.

### Pagelet

A composer without any data in it is useless. This is were pagelets step in. The only data a composer may contain is a list of ordered pagelets. Pagelets are made up of elements and properties.

![Pagelet data structure](images/pagelet_data_structure.png)

So what is the difference between properties and elements? Properties are language neutral whereas elements always belong to a specific language. In the example above you can see that the url to the image and the tags are language neutral properties and that the caption is an element available in the two languages English and German.

Those of you who looked attentively to the graphic above realized that there is more than one property named 'tag'. 


## Serialization types

### XML

### JSON