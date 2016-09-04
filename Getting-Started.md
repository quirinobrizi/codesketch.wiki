This section describes how to install and run Codesketch.

### Prerequisite

In order to install Codesketch the following software need to be present on your machine, please refer to the software documentation for information on how to install.

* [Docker](https://docs.docker.com/engine/quickstart/)
* [Docker Compose](https://docs.docker.com/compose/overview/)

When started the Codesketch requires 3GB of RAM, for a 6GB is recommended.

### Authentication

Codeskectch uses LDAP to manage access, at startup a defualt user is created with username codeskectch and password codeskecth. More users can be added via PHP OpenLDAP user interface. 

Jenkins and Sonarqube authentication is based on groups, as per [Artifactory OSS limitations](https://www.jfrog.com/confluence/display/RTF/Artifactory+Comparison+Matrix) groups based authentocation is not enabled for Artifactory, maning that whane creating new users the user need to be added to the relative group(s).
LDAP groups are defined as following:

 * *administrators* groups contains Jenkins administrators
 * *developers* group contains Jenkins developers
 * *sonar-administrators* group containins Sonarqube administrators
 * *sonar-users* group containins Sonarqube users

Default account are provided for PHP OpenLDAP and Artifactory (artifactory allows login using codesketch user as well):
* [Artifactory](https://www.jfrog.com/open-source/) - username: admin password: password, this is in addition to codesketch user and dedicated to administration activities.
* [PHP OpenLDAP](http://phpldapadmin.sourceforge.net/wiki/index.php/Main_Page) - username: admin password: password

### Installation

#### Vagrant
1. Download Codesketch latest release from th [releases page](https://github.com/quirinobrizi/codesketch/releases)
2. Extract the downloaded archive in your preferred folder (i.e. /opt/codeskech)
3. Move to the vagrant directory (i.e. cd /opt/codeskecth/vagrant)
4. [Install vagrant](https://www.vagrantup.com/docs/installation/) 
5. Start vagrant using ``` bash vagrant up ``` command

#### Manual
1. Download Codesketch latest release from th [releases page](https://github.com/quirinobrizi/codesketch/releases)
2. Extract the downloaded archive in your preferred folder (i.e. /opt/codeskech)
3. Move to the newly created directory (i.e. cd /opt/codeskecth)
4. issue the following command ```bash bash codesketch start ```

All the tools will be pulled and installed in you machine.

### Access the tools

To access the provided tools, map your machine or the vagrant guest machine IP address to the codesketch.internal DNS using  your hosts file.
One done tools are accessible from your browser access https://codesketch.internal.

### Limitations

* Data are stored in local volumes
* Codesketch is not high available 
