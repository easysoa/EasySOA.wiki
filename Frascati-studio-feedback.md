# FraSCAti Studio feedback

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

## Vocabulary

* On the welcome page: "Connection" -> Rather "Log in" or "Sign in"?
