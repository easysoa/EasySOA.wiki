For now, it's mainly FraSCAti Studio that is used as a blueprint of development platform integration.


## EasySOA with development platform (FraSCAti Studio, resp. Talend) - auth

### about auth :
* OAuth 2-legged : like server to server auth, with shared secret, see http://communitygrids.blogspot.fr/2009/01/simple-oauth-client-and-server-examples.html
* OAuth 3-legged : too complicated if such server to server auth is enough
* FStudio : login by web Basic auth, puts User in session (see http://websvn.ow2.org/filedetails.php?repname=frascati&path=%2Ftrunk%2Ffrascati%2Ffrascati-studio%2Fsrc%2Fmain%2Fresources%2FeasySoa%2FaccountCreation&peg=5233 ), no security interceptors and User merely passed to business services ; service : client of social (to publish listing) using Scribe, no server (potentially FraSCAti)
* Nuxeo : Basic, Form, JSR168 (using secret-based token, see PortalSSOAuthInterceptor), Anonymous, OAuth (2-legged POST only for forms, for UI only for Shindig etc.). Other trusting authenticators (ex. on host or token-based or SSL in FraSCAti) have to be written by calling Framework.loginAs(origPrincipal.getName()) or NuxeoAuthenticationFilter.loginAs(username) (see LoginAs operation)
* FraSCAti : client : Basic (only for configured "system" user), TLS/SSL ; server : TLS/SSL. CXF (& SCA) offer things for user-level auth but it requires integrating FraSCAti with it. See https://github.com/easysoa/EasySOA/issues/27
* Talend client : TODO Q ccarbone ? At login : use anything (Basic, OAuth) ; for service calls : one SSL certificate per Talend client is out of the question, OAuth 3-legged OK, any trusting auth (token-based, OAuth, SSL) OK, at worse "system"-level.

### Nuxeo calls FStudio
(for createProxy ; OPT copyApp before link ?)

login : system or user ?
* system : is enough if user provided by service in business data
* or user :
 * would require F / CXF trusting interceptor (TLS/SSL, or write Host/TokenTrustingInterceptor) because can't pass password or show social network ui
 * OPT FS as 3-legged OAuthProvider out of the question, and each user approving Nuxeo in its social network would be too cumbersome, LATER study FS as 2-legged OAuthProvider

=> solution :
* FraSCAti / CXF TLS/SSL trusting interceptor. If the client used in Nuxeo is FraSCati it's already configured.
* OPT LATER study FS as 2-legged OAuthProvider and TODO INRIA by FraSCAti Intent for CXF JARS OAuth filter http://svn.apache.org/repos/asf/cxf/trunk/rt/rs/security/oauth-parent/oauth/src/main/java/org/apache/cxf/rs/security/oauth/filters/OAuthRequestFilter.java http://cxf.apache.org/docs/jax-rs-oauth.html#JAX-RSOAuth-2legOAuthFlow (or by business code using @HeaderParam https://cwiki.apache.org/WINK/jax-rs-http-headers.html )

### FS (resp. Talend) calls Nuxeo Service/DevApp RegistryService
from respectively UI, Intent TODO INRIA

* login : system or user ? user is better because provides a lot of features in Nuxeo, if FraSCAti client doesn't provide auth login can be done by writing -Host/Token)TrustingAuthenticator in Nuxeo
* which auth ? not 2-legged OAuth because NuxeoOAuthFilter allows POST only in 3-legged ; otherwise by writing (Host/Secret)TrustingAuthenticator ; in Talend maybe Basic using Eclipse-stored passwords TODO Q ccarbone ?
* which client ? Jersey, OPT FraSCAti

=> solution :
* if 3-legged OAuth available (see below : TODO INRIA NuxeoOAuthImpl) use it ot make calls, using Scribe (as already in FacebookCatalogServices) or Jersey, using infos from db as in FacebookCatalogServices
* else use FraSCAti client and write (Host/Token)TrustingAuthenticator that extracts user login from business data and logs in Nuxeo (see loginAs)
* OPT or FraSCAti OAuth TODO INRIA write FraSCAti Intent and outbound CXF Interceptor using OAuthClientUtils as in http://cxf.apache.org/docs/jax-rs-oauth.html#JAX-RSOAuth-Clientsidesupport

### same users
In EasySOA distribution, ER / Nuxeo (users) (have to) exists before FS (users).

alternatives :
* A. OAuth : FS logins in "social" way against Nuxeo (requires writing NuxeoOAuthImpl) and creates the user account if it does not exist yet
* B. Basic : FS logins in Basic (NB. trusting not possible at login !) using Apache HTTPClient (FraSCAti Basic auth is only system-level) and creates the user account if it does not exist yet (requires writing it)
* C. FS imports existing ones (NB. mass linking not possible) and Nuxeo notifies FS when creating a user (not pretty)

=> solution :
* A. TODO INRIA NuxeoOAuthImpl (like FacebookOAuthImpl...)
* AT WORSE B. TODO INRIA write Basic login to Nuxeo and account creation
* OPT LATER2 FS Imports existing ones

### Nuxeo link to FStudio
Nuxeo link to FS (UI, newFromTemplateUsingWizard ; copyAppAndLink ?) => how not to login in FS ?

=> solution :
* for now will require another login
* OPT TODO OW, INRIA : in Nuxeo write links with secret-based tokens (as in PortalSSOAuthInterceptor), in FraSCAti write Intent & CXF Interceptor checking it (or in business code or Intent using @Header JAXRS parameter)
* OPT LATER2 study SSO at CXF level using SAML http://cxf.apache.org/docs/saml-web-sso.html
* OPT Nuxeo link to web explorer
* OPT LATER2 FS link to Nuxeo

### Solution summary
* creation at first login
* for login & creation : OAuth 3-legged if possible to complete for Nuxeo, else Basic (using custom client)
* AT FIRST for services no auth (but still provide user in business data), until they work
* when Nuxeo calls FraSCAti services in Studio : TLS/SSL
* when calling Nuxeo services :
 * if client is FraSCAti, provide user in business data and write custom trusting interceptor on Nuxeo side to log user in. NB. TLS/SSL can be used for trust (and confidentiality) but user still has to be logged in in Nuxeo.
 * migrating to FraSCAti server on Nuxeo side requires writing custom trusting Intent to log user in
 * Otherwise OAuth (but harder to migrate to FraSCAti server in Nuxeo), or in Talend maybe Basic using Eclipse-stored passwords TODO Q ccarbone ?