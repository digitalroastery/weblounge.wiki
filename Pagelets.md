# Introduction to Pagelets

All content of Weblounge Pages is well structured by Pagelets. There's no such thing like 'simple text page', but this can easily be achieved by the usage of pagelets.

Pagelets are a very flexible way to organize content on your pages. Basically a pagelet is just a collection of properties and elements which are rendered in a certain way.

Let's think of an easy to use image element: It should just embed an image from an URL (e.g from Flickr). Because your site is multi-lingual you want the caption to be dependent on the users language. Of course, everything needs to have 'tags' nowadays so let's add tags to the image Pagelet as well.

### Edit form

Pagelets don't need to be "programmed", the content structure (see elements and properties) is given by its edit form. If you add an 

```html
<form>
  <label for="property:image_url">Image URL</label> <input type="text" name="property:image_name"><br />
  <label for="element:caption">Caption</label> <input type="text" name="element:caption"><br />
  Tags
  <ul>
    <li><input type="text" name="property:tag"><li>
  </ul>
  <a href="javascript:addTagInput()">Add Tag</a>
</form>
```

#### Multi & single values

Each and every property or element may exist of one ore more value. It's about the developer of the edit form to decide if a value should be able to have multi values or not.

#### Elements

The elements of a pagelet are these part of the Pagelet which should be available in different languages. For our example this means that the caption should be an element since we want it to be translated to the sites languages. We only have one caption, so this will be a simple single-value element.

#### Properties

In opposite the elements, properties are the values which stay the same for all languages. The URL to the image should therefore be a property. Of course, this is not set in stone because maybe you want to display an other image for every language.

As you can see in the following 

![Pagelet data structure](images/pagelet_data_structure.png)

### Template

Just having the pagelet's data in the page but not displaying the data to the user browsing the page would be useless. How the data is rendered is set by the template of the pagelet. In our example the template would probably look something like this:

```html
<img src="${properties.image_url}">
<p class="caption">${elements.caption}</p>
```