# Sending or Receiving Mail

Sending or receiving mail is broken with certain mail servers.  AWS and Google require TLSv1.2 or later for communicating with their mail servers.  Currently, the mail service within Nuxeo supports TLSv1.1.  Attached to the repository is an `examples/java.security` file which selectively enables TLSv1.1 for this purpose.

To make use of the TLS configuration within the Docker image, copy the `examples/java.security` file to your `init` directory.

Add the following configuration to your `conf/system.conf` file:

```
JAVA_OPTS=$JAVA_OPTS -Djava.security.properties=/docker-entrypoint-initnuxeo.d/java.security
```