# Thoughts about the new Admin UI

## Pagelet editing

One of the key questions is where to place the controls. The important things to think about are mainly:
 
* How do the controls have to  be placed so they are not inferencing too much with the layout
* 

### Ideas


#### Sidebar (overlapping/non-overlapping)

Pros

* There's always enough place to put any amount of controls in it
* It is a common seen practice in modern editors (editors feel comfortable with it sooner)

Cons

* It needs some space on the screen


#### Moveable controls wheel

Instead of having fixed placed controls somewhere, there's a movable controls "wheel" (or something the like) which provides access to all the needed controls.


Pros

* Very low inference with the site design
* If wheel of the site is overlapping content, it can be moved to an other place/corner


Cons

* The usage pattern is may be not very obvious at the beginning


#### Standard themes dark & light

The pagelet editor should come with two default themes "dark" & "light". As a site developer I choose the default theme, which looks best on my site or I come up with an individual theme for my site.

## Resources/pages browser

#### Requirements

* Must run smooth also with a large (>100'000) amount of resources
* User must be able to find the desired resource within seconds! Therefore the "way of search" needs to be very well thought out. This means:
    * The user should not need to know too much about the internals (way, how resources are stored)
    * Ideally, there's not only one way to Rome :-) That means for example: Selecting the resource type (image/movie/file) should not only be possible by selecting them by checkboxes but also by typing something in the search bar or by keyboard shortcuts.
		