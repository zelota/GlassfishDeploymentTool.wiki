**Welcome to the GlassfishDeploymentTool wiki!**

This is a simple, minimal deploymanet tool for Glassfish.
I have createn it just for practicing for my own... and trigger ant script off.


_Using:_

It uses an XML config file for input parameter. The XML file describe all targets, data and commands.
(XML description see later)
It makes a log file. :)


_Features:_

- create, delete pool
- create, delete JDBC resources
- deploy, undeploy, redeploy application or component
- create, start, stop, drop domain


_Used techniques:_

- XML marshalling - JAXB
- XSD valdiation
- Logback


_Used tools:_

- NetBeans 8.0.2
- Maven
- Glassfish 3.1.2.2 / 4.1
- Git :)