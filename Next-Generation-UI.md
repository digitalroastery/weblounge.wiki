# Next generation UI for Weblounge

This document outlines the parts needed by the next generation UI of Weblounge.

The names chosen for the different parts are "work in progress" and may need additional discussion.

## Editor

The editor part of the UI is where the actual page content editing happens. It must run on top of a page (like it is seen by an end-user of the system) without breaking its functionality (layout, javascript, styling).

Beside editing of the content (see further sections) the editor must provide these functionality:

* Locking / unlocking of a page
* Publishing / unpublishing of a page
* Editing of metadata (title, description, tags, ...)
* Editing of security settings

### Pagelet Selection

A site may come with an unlimited amount of modules containing an unlimited number of pagelets. On one side the pagelet selection needs to provide access to all available pagelets, whereas on the other side it should also assist the editing user as good as possible in selecting the desired pagelet.

### Inline pagelet editing

For simple changes like text or true/false values, it must be possible to edit the pagelets "inline" which means without opening a editing form. There must be an easy way for pagelet developers to build inline editing in pagelets they build.

### Modal pagelet editing

For some advanced use-cases, opening an editing form (in a modal window or something similar) is still the best solution. Like with the inline editing capabilities it needs to be convenient for pagelet developers to define an editing form, e.g. by providing a rich javascript module library. For experienced user there must be an api to use, which allows them to develop tailor-made editing forms.

## Management Modules

Beside the editor the UI does need a kind of "management" modules as well. In a first step there'll only be system provided modules, but the management should follow a modular approach to allow the painless addition of custom management modules at a later point.

### Dashboard

The dashboard is the starting point of the management UI. It shows most relevant information about the system, dependent on the role the currently logged in user has.

The dashboard serves as a starting point for the other management modules. The navigation between the modules should be consistent through all the pages.

### Pages/Resources Manager

Beside its path, there's no hierarchical order of pages and resources in the content repository. Searching for pages should anyway be 