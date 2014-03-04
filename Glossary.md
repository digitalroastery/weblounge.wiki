# Glossary

As most of the software project Weblounge comes with its own terminology used to describe "things". Here you'll find short descriptions of the commonly used concepts and links to detailed explanations.


#### Action

Actions are mounted at a certain path. The override the contents of one or more composers of the parent page in the path.

See:

* [Introduction to Actions](Introduction-to-actions.md)
* [HTML Action](HTML-Action.md)
* [XML Action](XML-Action.md)
* [JSON Action](JSON-Action.md)

#### Composer

Composers are the editable areas of a page. They do not hold any content themselves and only contain Pagelets. A composer may be configured to inherit its content to sub-pages.

#### Image Style

Weblounge has an image resizing & cropping service which is configured by image styles. This way a high-res original image may be used in several dimensions and resolutions through out the site.

See [Introduction to Image Styles](Introduction-to-image-styles.md) for more information.

#### Job

Weblounge comes with support for Jobs which may be executed once on startup of the site or on a given schedule (like a cron job).

#### Module

Modules are containers for Pagelets, Actions, Image Styles and Jobs. A Module may be reused on another site.

See:

* [Module](Module.md)
* [Module Descriptor](Module-Descriptor.md)

#### Page

When we're talking about pages in Weblounge we usually mean the resource type "Page". This may be misleading to beginners since there's no clear distinction between the internal Pages (resource type) and what a visitor of the site is browsing.

#### Pagelet

Pagelets are the building-blocks of pages. Common pagelets are

* Title ()
* Paragraph (section title, text)
* Image (path to image, caption)

See [Pagelets](Pagelets.md) for more information.

#### Resource

A Resource is a generic form of content managed by Weblounge. This concrete Resource implementations come with Weblounge out of the box:

* Page
* Image
* File
* Movie

#### Site

A bundle of Modules & Templates is called a site. One installation of Weblounge may serve one ore more sites at a time. Sites can even be started and stopped during runtime.

See the following pages in the wiki for more information:

* [Site authoring](Site-Authoring.mc)
* [Site descriptor](Site-Descriptor.md)
* [Site bundle structure](Site-Bundle-Structure.md)
* [Site security](Site-Security.md)