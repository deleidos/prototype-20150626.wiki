Welcome to the prototype-20150626 wiki!

## Build and Install

**Prerequisites**  
It is assumed that the OS used to build the software does not require a proxy in order access to the internet for things like yum installs, maven dependency
resolution, etc....  If you are behind a proxy, please refer to the technology specific documentation for the prerequisites below 
on how to configure their installation and use to work behind a proxy.

**If building the code on a Windows 7 or better OS**  
* Sun JDK 1.7.x
* Apache Maven 3.x
* MongoDB 2.4.x

For Windows users who would like to use Virtualbox and Vagrant to provision a Centos 7 VM, Vagrantfile(s) are provided in this repo's 
docker & deployment projects for use.  Please see a brief description at the top of each respectively for additional information.

**If building on a Centos 7 or better OS**  
* OpenJDK 1.7.x
* Apache Maven 3.3.x
* Docker 1.6.x
* MongoDB 2.4.x

Once the above dependencies are satisfied, building the code including execution of applicable tests, can be
achieved by executing the following where you have cloned this repo:

```bash
mvn clean install
``` 

## DevOps
To learn more about this prototype's DevOps, [read the DevOps wiki page](./devops). 

## Infrastructure
To learn more about this prototype's infrastructure, [read the Infrastructure wiki page](./infrastructure). 

## Licenses
The works committed into this repository are licensed under [Apache 2.0](http://www.apache.org/licenses/LICENSE-2.0.txt
). Components used in the deployed prototype are subject to their respective open source licenses, which include, but are not limited to, [Apache 2.0](http://www.apache.org/licenses/LICENSE-2.0.txt
), [BSD License](http://www.opensource.org/licenses/BSD-2-Clause
), [CDDL 1.0](http://www.opensource.org/licenses/cddl1.php
), [Common Public License 1.0](http://junit.sourceforge.net/cpl-v10.html
), [Day JCR License](http://www.day.com/specs/jcr/2.0/license.html#day-jcr-license
), [EPL 1.0](http://www.eclipse.org/legal/epl-v10.html
), [GNU LGPL v2.1](http://www.opensource.org/licenses/LGPL-2.1
), [GNU LGPL v2.1 + Linking Over Controlled Interface](http://www.gnu.org/licenses/gpl-faq.html#LinkingOverControlledInterface
), [JavaMail License Agreement](http://download.oracle.com/otn-pub/java/licenses/javamail-1.4.4-oth-JPR_license_1.html
), [JDOM License](http://www.jdom.org/docs/faq.html#a0030
), [MIT License](http://www.opensource.org/licenses/MIT
), OFL 1.1, [OGC License](http://www.geoapi.org/license.html
), [Oracle Technology Network Development and Distribution](http://www.oracle.com/technetwork/licenses/distribution-license-152002.html
), [PostgreSQL License](http://opensource.org/licenses/postgresql
) and Public Domain. Plus, additional licenses for CentOS components, such as GPL v2 and GPV v3.