As a long-term objective, we want to replace the current Content Repository API by the well-known JCR (Java Content Repository) API. Since this is a huge move, we aim to do smaller steps. See the following roadmap for details.

### Nomenclature

#### Lookup Index:
The so-called **lookup index** holds the following information about all resources in a content repository:

* path-to-id list for finding a resource by its path
* reference-list to get information about resources referenced by other resources
* ?? anything else ??

**The lookup index needs to be consistent at all time!**


#### Search Index:
By the term **search index** we mean a query-able index. It not only provides a full-text search but also indexes the content repository by subject, author, creation date, ...


## Release 3.2.0
* **Encapsulate ElasticSearch:** Refactor code dealing with elastic search (Search Index). The Search Index should be an independent (OSGi) Service implementation. For updating the Search Index, each Content Repository instance needs to have a reference to a Search Index service.
* Implement Lookup Index for `FileSystemContentRepository` and `BundleContentRepository`.

## Release 3.3.0 (maybe)
* Finish work on JCR-based implementation of the existing Content Repository API. Current work is in branch entwinemedia/weblounge/f/jcr.

## Release 4.0.0
* Remove `FileSystemContentRepository` and `BundleContentRepository`
* Replace Content Repository API by JCR API
