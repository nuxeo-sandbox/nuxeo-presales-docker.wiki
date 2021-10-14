# Sending or Receiving Mail

Sending or receiving mail is broken with certain mail servers.  Currently, the mail service within Nuxeo supports TLSv1.1 but it is disabled in Java 11 and later. You may need to enable TLSv1.1 in these cases. To do so:

* Copy the [examples/java.security](https://github.com/nuxeo-sandbox/nuxeo-presales-docker/blob/master/examples/java.security) file to your `init` directory
* Copy the [examples/java.security.conf](https://github.com/nuxeo-sandbox/nuxeo-presales-docker/blob/master/examples/java.security.conf) file into your `conf` directory.
* Run `nx new` to pick up the changes.
