This section has been built on first user feedbacks. It lists topics that have not yet or only partially been considered. Since most are Nuxeo-related, insight from Nuxeo people is valuable.

## Document lifecycle
* **Need:** Allow to distinguish documents whose metadata have been user-validated from the document who have only been generated (and might be irrelevant).
* **Current state:** Nothing done yet.
* **Issues:** N/A
* **Todo:** Specify precisely the lifecycle needs/use cases, implement (by using Nuxeo's workflow system?)
* ideas : "temporary" boolean metadata and / or "default appli", per user or even workflow driven validation

## Authentication
* **Need:** A way to authenticate access to the registry for users, and to the REST APIs.
* **Current state:** Only one account (Administrator) + auth. disabled for the REST APIs.
* **Issues:** Before auth was disabled, any call to the EasySOA REST API when not authenticated redirected to the login page (didn't request for basic HTTP auth like restlets did).
* **Todo:** Get information on how to integrate with LDAP, and especially how Nuxeo handles authentication through REST.
* Ideas : several different topics : SSO (when already logged in discovery client don't ask for relog when going in nuxeo and vice versa), SSO login (at web discovery client load, redirect to nuxeo login page configured with custom success and error pages), SSO json calls (passing the auth token). NB. auth architecture (like Nuxeo's AuthService being implemented on top of an LDAP or of its own) is not an issue here.

## Adapted document views
* **Need:** Show service information in a relevant way for business users, developers and administrators.
* **Current state:** Implemented "virtual navigations", one for each of the 3 actor types.
* **Issues:** Services for exemple still show all technical information to business users
* **Todo:** How to customize in a more in-depth way how the registry is shown to the different profiles?

## Document relations
* **Need:** Implement complex relations between documents (ex: n-n relations). Necessary to introduce Environments, Service references, etc.
* **Current state:** Mostly agregation relations. "Service references" only store their respective service ID to dynamically build a link to the document, thanks to a custom widget.
* **Issues:** Agregation apart, relations between documents are badly represented. Nuxeo's "relation" system was also tried, but proved to be quite difficult to use programmatically (mainly web cache issues).
* **Todo:** How could we store links to documents as metadata? Is there another way to do something similar ? NB. Nuxeo has several relation mechanisms : [RDF predicates] (http://community.nuxeo.com/5.3/books/nuxeo-book/html/relation-service.html), VocabularyService, [Nuxeo Document proxies] (http://community.nuxeo.com/5.3/books/nuxeo-book/html/nuxeo-platform-documentLink.html), [new relation document types] (http://forum.nuxeo.com/m/12299/)