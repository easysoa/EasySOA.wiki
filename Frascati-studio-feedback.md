# FraSCAti Studio feedback

In my case (Jeremie) : Make a try with the online FraSCAti studio.
- Account creation : No problem to report.
- Application creation : Using the w3schools temperature converter example available at http://www.w3schools.com/webservices/tempconvert.asmx. No problem to report.
- Application deployment on jelastic : no problem to report during the first try (24/04/2012). On the second try today (26/04/2012), the undeployment works but when i tried to deploy the application again, got an error (Exception trying to deploy contribution in: http://frascati-deployment.jelastic.com/deploymessage: Error while trying to deploy the zip)
- FraSCAti explorer : get the proxied form to send a request to the temparature converter service : it works. 

## Bugs
* **Minor**: When using the ProxyWSDL template to create an app, got a stacktrace when clicking 'load' when the URL is empty (see [screenshot](https://github.com/easysoa/EasySOA/wiki/img/fstudio/error2.png))
* While on the application editor:
  * **Minor**: JS error on service.html during startup: l. 138 > `$("#edit").cluetip is not a function` (error has no apparent effect on the app)
  * **Minor**: I can create several components with the same name, which leads to some minor issues
  * **To reproduce**: The browser froze (infinite JS loop?) while clicking around some buttons (no clear report, sorry)
* **Blocking**: The 'friends services' page don't work (see [screenshot](https://github.com/easysoa/EasySOA/wiki/img/fstudio/error3.png))
* **Major**: Unclear error while deploying a test app  (see [screenshot](https://github.com/easysoa/EasySOA/wiki/img/fstudio/error4.png)). For example, see the "temp" app. by user "Marwane KalamAlami", generated from a WSDL. (Maybe the cloud service is broken?)

## User experience

* **Medium**: Tried to create app with the ProxyWSDL template. It threw an unclear error message (see [screenshot](https://github.com/easysoa/EasySOA/wiki/img/fstudio/error1.png)) when I clicked Create application, because I didn't get I had to click the "load" button to choose a service before to create the app.
* **Minor**: On account creation, errors should be displayed in red (it took me some time to figure out Studio didn't want to create my account because I used a dash in the name)
* **Minor**: Each time a page loads, some raw text (black on white Times New Roman) is displayed for a short time (User name + My space/Logout links), which is not very aesthetic.
* **Minor**: The "Mail" button redirect on a 400 error page.
* **Medium**: When an application is deployed, a new page with FraSCAti explorer is opened. How to retrieve/reopen this page once this one has been closed. There is no button or I don't find it.
* **Minor**: In the "Modify my informations" page, the town is not correctly displayed (eg : org.easysoa.model.Town@37350d59).
* **Medium**: In the "Find application" page : When entering a keyword in the search field, the returned result is correct but it is not possible to do anything with the result. I think a good idea will be to return a link to open the application.
* **Minor**: In the "Friend service" page : There is a problem with the page title : "$friend.getUserName() $friend.getSurname() services" is displayed instead of the friend name.
* **Minor**: In the 'Friend request' page, there is a problem with the display of town and country (Town : org.easysoa.model.Town@37350d59, Country : $friendRequest.getOriginUser().getCountry()).

## Vocabulary

* On the welcome page: "Connection" -> Rather "Log in" or "Sign in"?
