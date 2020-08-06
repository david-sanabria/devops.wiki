# Environment Parts Manifest
This page provides a breakdown of the components that make up each environment. It can be roughly approximated with a CMDB. The content is given in increasing levels of details, which will be elaborated over time.

## Environments List
The following list of environments is kept in sync with environments as they are built or planned. Functional Descriptions of each [Environment Class](https://github.com/ca-cwds/devops/wiki/Configuration#environment-classes) can be found in the [[Configuration|Configuration]] Page.

### Application Environments
* APP00 - Application Cocina (Template for application environments)
* INT01 - Intake Integration
* PROD - Production
* PERF - Performance Testing and Staging

The following new app environments will be added in PI-2 (ends June 05, 2017)
* INT02 - (open)
* INT03 - Intake Dev Integration
* INT04 - CALS Integration
* INT05 - (open)
* SYS01 - System Integration

### Management Environments
* MGMT00 - Management Cocina
* MGMT - Production Management


### Training Environments
* TRN00 - Training Cocina
* TRN01 - Intake Integration Sandbox
* TRN02 - Sandbox Staging
* SANDBOX - Pre-release demo environment

### Web Environments
* WEB00 - Web Cocina
* WEB01 - Web Integration

# Parts by Environment Type
The following sections list the Amazon services and application components that comprise each environment. Services and Components that are common to each environment are lists in the initial Common Parts section. Version numbers are not provided here, but the team is working to catalogue all components, dependencies, and versions into a configuration and dependency management document and supporting process.

## Common Parts

### Amazon Services

* Virtual Private Cloud (VPC)
* Elastic Compute (EC2)
* CloudTrail
* CloudWatch Logs
* CloudWatch Metrics
* CloudFormation
* Relational Database Service (RDS)
* Elastic Load Balancer (ELB)

### External Services

* GitHub
* DockerHub
* New Relic APM
* Code Climate

### Software

* Ansible
* Jenkins
* Git
* Docker
* Amazon Linux (Based on RHEL)

--------

## Application Environment

### Software

* Apache
* AWS CloudWatch Logs Agent
* File Beats Agent (ELK Stack)
* Snort
* Sophos AV
* Docker
* Amazon Linux AMI
* NGINX
* Network
* PostgreSQL Database
* DB2 Database
* Redis Database
* Elastic Search
* Jenkins (slave)


## Docker Container Images

* NGINX
* Intake GUI
* Intake API
* Perry API
* Dora API
* CALS GUI
* CALS API

## Management Environment
* OpenVPN
* Jenkins (Master)
* ELK Stack

## Training Environment

### Container Images

* PostgreSQL Database
* DB2 Database
