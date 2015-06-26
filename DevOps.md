## Continuous Integration
[![Build Status](http://jenkins.openfda.deleidos.com:8080/buildStatus/icon?job=prototype-20150626_master)](http://jenkins.openfda.deleidos.com:8080/job/prototype-20150626_master/)  
Jenkins is an awesome piece of software that we have utilized for the continuous integration (CI) environment.  Jenkins jobs are configured to both build and test the software frequently, and also orchestrate the deployment of the Docker containers supporting the prototype to the provisioned EC2 instances. Status of the compilation/testing/packaging of the software can be viewed at the top of this section via the "Build Status" button.

Typically a Jenkins master/slave CI environment is used to accommodate an evolving software code base's compilation, testing, packaging and deployment requirements, but for the purposes of simplicity and the size of the prototype, a single instance configuration of Jenkins was provisioned.

## Continuous Monitoring
Since the prototype is deployed to a Docker execution environment the traditional OS metrics tools (Cloudwatch, Ganglia, Graphite, Nagios, etc..) could be used however; it was chosen to use the similarly awesome Cadvisor monitoring tool to provide both traditional OS and container metrics.  The Cadvisor interface is 
view-able here: http://openfda.deleidos.com:8080
Application health monitoring is also something that is traditionally configured to provide near real time information pertaining to the health of the various tiers of the application.  For the purposes of the prototype, a simple set of monitoring check(s) have been added with a very simple notification path in Jenkins.

## Configuration Management 
Ansible was used to orchestrate the installation and configuration of a Centos 7 OS (currently using the official EC2 AMI) used for hosting the prototype. The Ansible playbook is run in Jenkins for continuous deployment. However, the Ansible playbook can be run outside of the Jenkins environment as was done for the development and testing of the deployment approach.

## Continuous Deployment
[![Deployment Status](http://jenkins.openfda.deleidos.com:8080/job/Deploy_Prototype/badge/icon)](http://jenkins.openfda.deleidos.com:8080/job/Deploy_Prototype/)  
A Jenkins job allows for the automated deployment of the prototype to one or more Centos 7 instances.   A Vagrantfile is provided in the deployment project which will allow you 
to configure a simple control machine outside of the Jenkins environment to use for development/testing.  The status of the deploy can be viewed at the top of this section via the "Deployment Status" button.
