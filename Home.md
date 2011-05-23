
---++ showing the demo
Here are all the steps required to make it work.

NB. TODOs are potential improvements, OKs are done improvements, FAQs have to go in the FAQ.


---+++ Installing from the prepackaged VM
   * install virtual box
   * get the prepackaged demo vm
   * run it on virtualbox
   * start it, see below

---+++ Installing from the archive
install prerequisites (see also env dev conf)
   * Java JDK 6
   * node.js

get the archive (or build it, see env dev) and untar it

configure the browser to use the web proxy as proxy
   * FAQ if it seems the browser doesn't use the web proxy, check the configuration for proxy exclusions, ex. 'localhost, 127.0.0.1, '

(re)start the demo
   * using the start script (webserver, web proxy ; Nuxeo, service proxy ; Pure Air Flowers demo web service)
   * (to reinit the demo, rather restart the web server, force reload Discovery Client page, delete old & unwanted services in Nuxeo)
   * the demo root is at http://127.0.0.1:8083 (it should open a web page, else go there)
   * Nuxeo is at http://127.0.0.1:8080/nuxeo , the Discovery Client at http://127.0.0.1:8083/client , the Service Scaffolder at 

If it is the first time, configure Nuxeo using the online wizard
   * select "embedded database"
   * FAQ if restart doesn't work at the end of the wizard, restart manually after setting in bin/nuxeo.conf the property :
nuxeo.wizard.done=true
   * FAQ to restart Nuxeo manually, click on Stop in the Launch user interface or launch bin\Stop Nuxeo.bat, check it is stopped in the windows Task Manager, then click on Start or launch bin\Start Nuxeo.bat

---+++ Running the demo scenario
(for auth) connect to Nuxeo
   * TODO SSO

From the demo root at http://127.0.0.1:8083, go to the Discovery Client page

There click on the mock intranet home page, and then on the Services page
   * (for cache) force reload the Services page _after having opened it in a dedicated tab_ (http://127.0.0.1:8083/services.html)

The service's descriptor should be detected and shown on the left of the Client.

Select it, change the extracted metadata above, and click on "save" to put it in Nuxeo.

From the demo root, go in nuxeo and from there in the "services" folder, the registered service should be there
   * (if already there) refresh the folder by clicking on the appropriate icon

Click on the service : it shows business metadata, and is linked to its descriptor

From there, click on the "call it" button : it goes to the Service Scaffolder

In the Service Scaffolder, enter a value in the input field and click submit : the response comes back

Now click quickly several times on the submit button
   * after a few times, it should show an error,
   * because the service proxy layer is configured with a "fuse" behaviour protecting from too much use.


---+++ More FAQ
node.js : if DNS error (in npm, proxy...) such as
Error: ECONNREFUSED, Could not contact DNS servers
    at IOWatcher.callback (dns.js:74:15)
   * offline, use 127.0.0.1 rather than localhost
   * and online, add (google) nameservers in /etc/resolv.conf :
nameserver 8.8.8.8
nameserver 8.8.4.4
   * see https://github.com/isaacs/npm/issues/79 https://github.com/joyent/node/wiki/Building-node.js-on-Cygwin-%28Windows%29



---++ demo improvements
(mdu win) "error downloading wsdl" -> OK patched by mka

(mdu win) FAQ node.js offline dns :
   * replace localhost by 127.0.0.1 (and when filtering the proxy's own messages) -> OK 20110520 patched by mdu
   * TODO replace localhost by 127.0.0.1 in proxied message ??
   * TODO proxy existing proxies ?!
   * FAQ node : DNS error (in npm, proxy...) such as
Error: ECONNREFUSED, Could not contact DNS servers
    at IOWatcher.callback (dns.js:74:15)
   * solution :
      * offline, use 127.0.0.1 rather than localhost
      * and online, add (google) nameservers in /etc/resolv.conf :
nameserver 8.8.8.8
nameserver 8.8.4.4
      * see https://github.com/isaacs/npm/issues/79 https://github.com/joyent/node/wiki/Building-node.js-on-Cygwin-%28Windows%29

(mdu win) FAQ node.js module relative path :
   * pb : doesn't find custom modules
   * solution : use launch scripts (rather than rajouter webserver/ ou proxyserver/ dans les require) OK patched by mdu

TODO PAF intranet cache
   * alt HTTP header nok car si en cache pas de requête
   * alt par HTML META mais nok si déjà en cache http://127.0.0.1:8083/intranet/img/bann.jpg http://www.commentcamarche.net/forum/affich-28946-gestion-du-cache-du-navigateur
   * alt bouton suppl dans client pour indiquer les pages à recharger avec une "autre" url i.e. en la proxypassant par serveur, voire auto toutes les 1s



------
---++ setting up the dev env

---+++ System dependencies
   * required : git, openssh (for github), ruby (for buildr)
   * optional : vim (for conf files, or other shell editor), wget (for HTTP tests), gcc/make/automake/autoconf/python (if you choose to build node.js)
   * linux : get them using your favorite package manager
   * windows : install cygwin by getting it from http://www.cygwin.com/install.html and executing setup.exe, and configure it with said dependencies

---+++ Java
Install JDK 6
   * setup the JAVA_HOME environment
   * and twice in Eclipse : Preferences > default JDK, AND in Eclipse Maven : default

---+++ node.js
linux :
   * get and build it (requires gcc, autoconf, automake, python) :
git clone --depth 1 https://github.com/joyent/node.git
./configure
make
sudo make install
   * OR install it as packages

windows :
   * get and install binaries from http://node-js.prcn.co.cc/ (NB. uses its own cygwin)
   * OR ge the code and compile it with cygwin as in linux

more at https://github.com/joyent/node/wiki/Installation

---+++ git
If you don't have one, generate your ssh identity :

linux :
do
ssh-keygen -t dsa

windows :
in the cygwin shell do
ssh-user-config
and copy the generated .ssh/ files to your home, and there in ssh/ because eclipse needs it, see 
http://www.slideshare.net/loianeg/using-the-egit-eclipse-plugin-with-git-hub-2578587

more at http://inside.mines.edu/~gmurray/HowTo/sshNotes.html

---+++ Maven
(to build frascati and nuxeo)

(requires Java)

get and install the latest Maven 2.x
   * inclding setup of MAVEN_HOME and PATH
   * if running it from Eclipse, configure it in Eclipse as an "external installation" of Maven
   * tested on maven 2.2.1

FAQ problems compiling frascati (such as blocks on downloading maven dependency tree)
   * frascati is incompatible with Maven 3, use the latest Maven 2.x instead

---+++ buildr
(to build the release)

on linux, install rubygems using your favorite package manager, then do
gem install buildr

on windows (using cygwin with wget, ruby) in the cygwin shell, do
wget http://rubyforge.org/frs/download.php/45905/rubygems-1.3.1.tgz
tar xfz rubygems-1.3.1.tgz ; cd rubygems*
ruby setup.rb
gem install buildr

more at http://buildr.apache.org/installing.html

---+++ Tools
Your favorite code editor or IDE, such as :

Eclipse Classic / EE (at least check you have the XML editors) and the plugins for :
   * Maven (FAQ remember to configure it to use your external Maven 2 installation)
   * EGit : great for visual comparison, BUT more complicated to use than the shell (especially with github upstreams), and not as stable (UI bugs). More at http://www.vogella.de/articles/EGit/article.html
   * SVN

Useful Firefox plugins
   * SOA Client for Firefox
   * REST Client for Firefox
   * Firebug
   * put tabs to sleep when not used https://addons.mozilla.org/en-US/firefox/addon/bartab/

Others
   * soapui
   * wget --post-data='a=b' url

---+++ Conclusion
Once done, the PATH env var should look like :
   * on windows :
C:\Program Files\PHP\;%SystemRoot%\system32;%SystemRoot%;%SystemRoot%\System32\Wbem;C:\dev\easysoa\node-0.4.7-i686-pc-cygwin\bin;C:\Program Files\Java\jdk1.6.0_14\bin;C:\dev\easysoa\apache-maven-2.2.1\bin


---++ building the demo
see distrib readme

frascati :
   * build problem : full build requires frascati dependencies download -> can't change that
   * release problem : custom launchers don't work -> replaced by custom distribution by INRIA, TODO end of May patched release


------
---++ git quickstart
creating a new repo :
   * create easysoa-myrepo in github in the easysoa organization, then
mkdir easysoa-myrepo
cd easysoa-myrepo
git init
git remote add origin git@github.com:easysoa/easysoa-myrepo.git

getting your existing repo : clone it by
git clone git@github.com:easysoa/easysoa-myrepo.git

update and commit :
git fetch origin
git merge origin/master
# check whether there is any merge work left to do :
git status .
# commit all (for finer control, use add / remove) and enter a commit message :
git commit -a
git push origin

forking someone else's repo
   * at the beginning, fork it as your own on github http://help.github.com/fork-a-repo/
   * then clone yours :
git clone git@github.com:easysoa/easysoa-myrepo.git
   * and add the upstream remote :
git remote add upstream git@github.com:someoneelse/easysoa-myrepo.git
   * when updating, first fetch and merge from the upstream remote :
git fetch upstream
git merge upstream/master
   * to ask for contributing your commits to the upstream, do a Pull Request on them

FAQ
   * when working less often than others, avoiding big merges for small commits : rebase http://book.git-scm.com/4_rebasing.html
   * moving a repo from your account to the easysoa organization : clone --bare, then push --mirror http://help.github.com/moving-a-repo/
   * git can't work because of an index-lock file in .git/ : with EGit doesn't work, with shell just remove it
