The first step you should do is installing ruby on rails Framework, and get Nuxeo.

## Install Ruby on Rails

Recommanded version >=Ruby 1.9.3p194, download the sources on [ruby on rails](http://www.ruby-lang.org/en/news/2012/04/20/ruby-1-9-3-p194-is-released/) and follow the instructions of the readme file.

When you finished the ruby installation, run the commands:
* `sudo gem install rails` _install the rails gems_
* `sudo gem install thin`  _install thin server for start the application_

## Download and configure the application

Clone the git repository: `git clone git://github.com/wilfried2006/easysoamonitoringrails.git`
 
Enter in the *easysoamonitoringrails* folder, and run these commands:

* `bundle install`    _This install all the needed gems of the application_
* `rake db:create`    _This will create a sqlite database in the db's folder of the application_
* `rake db:migrate`   _This will create all the tables needed subscriptions, users..._
* `rake db:seed`      _This will insert some data in the tables previously created_

## Configure Nuxeo 

Start nuxeo using the 8080's port. connect yourself as Administrator, then access to  
'Admin Center' -> 'Oauth OpenSocial'->'Consumers' then add a new one with these properties: 

* Consumer Key: **bob**
* Consumer Secret: **bob**
* Allow OAuth verifier check bypass:	**Yes**
* Enabled:              **Yes**
	
Now your nuxeo is ready to share with the rails application.

## Launch the application

In the main application folder run the command:   

thin start        _This will launch a rails web server_ 

Access this url http://localhost:3000/users/connexion with your prefered web vbrower.

Then enter login and password, this will redirect you to the nuxeo authorize url, enter your nuxeo's nuxeo information then It will ask you about the time you want your access token been available.
if you are already registered in the application database, you will be redirect to the welcome page, if not you will be redirect to the register page,If you complete and validateteh form you will access to the welcome page.


## Essentials Steps
 
Nuxeo should run at 8080.

You should use the same username for both applications (Nuxeo and Rails application).

You should configure a oauth's consumer in nuxeo.
