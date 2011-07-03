This section contains a list of topics that have not or only partially been considered. 

## Authentication
* **Need:** A way to authenticate access to the registry for users, and to the REST APIs.
* **Current state:** Only one account (Administrator) + auth. disabled for the REST APIs.
* **Issues:** Before auth was disabled, any call to the EasySOA REST API when not authenticated redirected to the login page (didn't request for basic HTTP auth like restlets did).
* **Todo:** Get information on how to integrate with LDAP, and especially how Nuxeo handles authentication through REST.

## Adapted document views
* **Need:** Show service information in a relevant way for business users, developers and administrators.
* **Current state:** Implemented "virtual navigations", one for each of the 3 actor types.
* **Issues:** Services for exemple still show all technical information to business users.
* **Todo:** How to customize more in-depth the way the registry is shown to the different profiles?