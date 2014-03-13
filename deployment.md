To Deploy the  OSIAM "addon self administration" please follow the following steps.

## Preconditions
This module needs a pre-installed mail server on the current System. The configuration is up to the operator, apart from the important parts for this module. These are the SMTP-port and the hostname. More information on the configuration in the following chapters.

## The operating system
The add on self administration depends on the following OSIAM projects:

* [OSIAM server](https://github.com/osiam/server/wiki)
* [OSIAM scim schema](https://github.com/osiam/scim-schema/wiki)
* [OSIAM connector4Java](https://github.com/osiam/connector4java/wiki)

We recommend to choose the latest OSIAM release version.
 * OSIAM server release repository: http://maven-repo.evolvis.org/releases/org/osiam/
 * OSIAM server gitgub release tags: https://github.com/osiam/server/releases

 * OSIAM scim schema maven release repository: http://search.maven.org/#search|ga|1|a%3A%22scim-schema%22
 * OSIAM scim schema github release tags: https://github.com/osiam/scim-schema/releases

 * OSIAM connector4Java maven release repository: http://search.maven.org/#search|ga|1|a%3A%22connector4java%22
 * OSIAM connector4Java github release tags: https://github.com/osiam/connector4java/releases

  
Download the OSIAM .war file for the registration-module

`$ wget http://maven-repo.evolvis.org/releases/org/osiam/osiam-registration-module/<VERSION>/osiam-registration-module-<VERSION>.war`

and the OSIAM sources

`$ wget http://maven-repo.evolvis.org/releases/org/osiam/osiam-registration-module/<VERSION>/osiam-registration-module-<VERSION>-sources.jar`

and unpack the sources

`$ unzip osiam-registration-module-<VERSION>-sources.jar`