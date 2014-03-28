## Preconditions
This module needs a pre-installed mail server on the current System. The configuration is up to the operator, apart from the important parts for this module. These are the SMTP-port and the hostname. More information on the configuration in the following chapters.

## The operating system

Please install at least version 0.19 of the [OSIAM server](https://github.com/osiam/server/wiki/detailed_reference_installation).

**TODO installing addon-self-administration needs to be rewritten after the release location is known**


We recommend to choose the latest OSIAM release version.
 * Release Repository: http://maven-repo.evolvis.org/releases/org/osiam/osiam-server-parent/
 * GitHub Release Tags: https://github.com/osiam/server/releases

Download the OSIAM .war file for the registration-module

`$ wget http://maven-repo.evolvis.org/releases/org/osiam/osiam-registration-module/<VERSION>/osiam-registration-module-<VERSION>.war`

and the OSIAM sources

`$ wget http://maven-repo.evolvis.org/releases/org/osiam/osiam-registration-module/<VERSION>/osiam-registration-module-<VERSION>-sources.jar`

and unpack the sources

`$ unzip osiam-registration-module-<VERSION>-sources.jar`

## Deployment into the application server
To deploy the addon-self-administration into Tomcat server the downloaded .war files need to be renamed and moved into Tomcat's webapp directory:

`$ sudo mv osiam-auth-server-<VERSION>.war /var/lib/tomcat7/webapps/osiam-auth-server.war`

For further information on Tomcat's configuration and how to add the /etc/osiam folder to the classpath, [read this section](https://github.com/osiam/server/wiki/detailed_reference_installation#wiki-deployment-into-the-application-server):