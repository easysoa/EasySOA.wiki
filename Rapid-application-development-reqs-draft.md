> &laquo; [Survey: rapid web application development](Survey%3A-rapid-application-development)

## R2 Dedicated EasySOA Core requirements

a.k.a. web RAD for developing additional, specific EasySOA Core modules with UI & persistence, such as Service Exchange Event subscribers management.

* As EasySOA module owner, I want to develop a module's UI & business logic, or even persisted model, and integrate with EasySOA's Core display, query and populate SOA model repository & service registry, make my module useful in Service Use Portal, or use further EasySOA features (use Light proxies...). However, service logic (new Light features...) have to be done elsewhere (ex. on FraSCAti).
   * 1. UI & its configuration
   * 2. logic & its configuration
   * 3. Integration with EasySOA Core i.e. Nuxeo (document services, UI, authentication), but also FraSCAti
   * 4. maven integration etc.
   * 5. model & its persistence

Web RAD is not the first, all-around choice for this, but could be for small modules or to prototype new ones.
