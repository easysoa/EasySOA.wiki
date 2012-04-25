> <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/1/1f/Nuvola_France_flag.svg/50px-Nuvola_France_flag.svg.png" height="20" /> Article written in French

# Veille Node.JS

Pour le moment la tendance est surtout à prendre les modules que l'on veut et les intégrer ensemble selon ses besoins.
Il y a quelques repos qui proposent des points de départ pour des applications web en packageant quelques modules ensemble:

* [backbone-express-mongoose-socketio](https://github.com/datapimp/backbone-express-mongoose-socketio)
* [express-mvc-bootstrap](http://cliftonc.github.com/express-mvc-bootstrap/)

On commence néanmoins à trouver des frameworks plus complets et cohérents, notamment GettyJS et RailwayJS (le premier est un peu plus mature, le second plus complet), qui s'inspirent tous deux de Ruby on Rails. **[MàJ: Voir aussi [Chaplin](https://github.com/moviepilot/chaplin) sorti en février, basé sur Backbone]**

## RailwayJS (http://railwayjs.com/)

* Full MVC stack
* Resource-based routing
* ORM (mysql, mongodb, redis, neo4j)
* Multi-locale support
* Coffee-script support (howto)
* Generators for model, controller, scaffold
* Testing: nodeunit, cucumis, code coverage reporting
* Debugging: railway console
* Templating (EJS, Jade)

## GettyJS (http://geddyjs.org/)

* MVC
* Resource-based routing
* App and resource generators
* Content-negotiation
* Templating (EJS)
* No ORM, but data validation
* Basic testing

## FlatironJS (http://flatironjs.org)

* Split in independent components
* Routing - component 'Director'
* Templating - component 'Plates'
* ORM (Mongo, CouchDB, Redis, etc). - component 'Resourceful'

## Play Framework (http://www.playframework.org/)

* MVC (The same way like Symfony , CakePHP or Rails but in Java)
* ORM (JPA, Hibernate, EJB... compatible)
* Routing file which uses Url rewriting (for nice Url)
* Templating (with Scala)
* MultiDatabase support (MySQL, PostGreSQL...)
* Authentication and Authorization (by roles)
* Asynchronous calls and Internationalization
* Maven compatible
