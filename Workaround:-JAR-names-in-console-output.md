Since LTS 2021 Nuxeo prints JAR file names in the log on each line. It makes the logs harder to read. You can disable this:

* Edit `init/log4j2.xml`
* Under "Preserve messages in a local file" add `%ex` after `%m%n`
* Under "Append messages to the console" (SYSTEM_OUT) add `%ex` after `%m%n`

There is an example `log4j2.xml` file in the `examples` folder that has these changes already implemeneted.