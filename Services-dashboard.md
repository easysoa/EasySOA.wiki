A Nuxeo "gadget" was created to introduce the idea of monitoring the SOA model.

Thanks to the [[Discovery by Monitoring]] component, we are able to provide information to the model on calls to services. Currently, the component notifies Nuxeo of how many times each service has been called: this can be used to store the total call counts, and display them as a simple widget. 

The gadget can be accessed from **Dashboard > Add a Widget > Utilities > EasySOA Stats**.

[[dashboard.png]]

### Disclaimer

In the **0.2** demo, the dashboard has caching issues. At the moment, the **master** version doesn't work at all.