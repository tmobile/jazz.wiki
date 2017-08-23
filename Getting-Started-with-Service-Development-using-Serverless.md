# Overview

To start creating your 'serverless' services by using the Jazz Framework, use the "Jazz self-service portal" to start creating your services, for which you can start by installing the Jazz framework and the installation steps are located at https://github.com/tmobile/jazz-installer/blob/master/README.md.

Post installation of the Framework, refer to the installer created settings.txt - which contains details about the Framework's 
 * Jenkins server URL

   User credentials to used for Jazz installed Jenkins server - Username/Password: jenkinsadmin/jenkinsadmin

 * BitBucket server URL

   User credentials to used for Jazz installed BitBucket server - Username/Password: jenkins1/jenkinsadmin

 * Jazz Web Application server URL

   User credentials to used for Jazz UI - Username/Password: jazzuser/Welcome@2Jazz

Using the [Jazz Web Application](https://github.com/tmobile/jazz-core/wiki/Jazz-UI---Overview) server URL you could create new API Services.

# Jazz Framework Overview


* [Supported Services](https://github.com/tmobile/jazz-core/wiki/Getting-Started-with-Service-Development-using-Serverless#supported-services)
* [Service Creation](https://github.com/tmobile/jazz-core/wiki/Getting-Started-with-Service-Development-using-Serverless#request-for-service-creation)
* [Development workflow](https://github.com/tmobile/jazz-core/wiki/Getting-Started-with-Service-Development-using-Serverless#development-workflow)
* [Monitoring Build & Deployment status for the service](https://github.com/tmobile/jazz-core/wiki/Getting-Started-with-Service-Development-using-Serverless#monitoring-build--deployment-status-for-the-service)


## Supported Services

You can create services of the following service types using the serverless framework. This list will continue to grow.

* RESTful APIs
* Lambda Functions (coming soon)
* Static Websites (coming soon)

## Request for Service Creation

To create Developer Serverless Services using Jazz Framework - please refer the [Jazz UI - Create Services steps](https://github.com/tmobile/jazz-core/wiki/Jazz-UI---Overview#create-service-developer-api-service-page).

 1) In essence the input details that is needed is as follows:

 -----------------------------------------------------------------------------------------------------------------------------------
| Service Type 	| Rest API                         	| Lambda(Coming soon)                  	| Website(Coming soon)                          	|
|--------------	|----------------------------------	|----------------------------------	|----------------------------------	|
| Inputs       	| Domain Name                      	| Domain Name                      	| Domain Name                      	|
|              	| Service Name                     	| Service Name                     	| Service Name                     	|
|              	| Service Description*             	| Service Description*             	| Service Description*             	|
|              	| Service Runtime**                  	| Service Runtime*                  	| Service Runtime*                  	|
 -----------------------------------------------------------------------------------------------------------------------------------

*coming soon

**supports Java currently.

 2) Post Creation of the service the Jenkins Job - [Create service](https://github.com/tmobile/jazz-core/wiki/Jazz-Framework-CI-CD-using-Jenkins#create-service) will be called to create the service.

 3) On successful service creation, you could view your new Service listed in the [Services Catalog Listing page](https://github.com/tmobile/jazz-core/wiki/Jazz-UI---Overview#services-catalog-page)

 4) When you [View the services details](https://github.com/tmobile/jazz-core/wiki/Jazz-UI---Overview#view-service-details), you will be provided with a git url (bitbucket) to which you can start committing your code to. 

 5) The Bitbucket repository will have a pre-loaded template for developing your service. Which is a fully functional service with boiler plate code.
    Further the service is ready for Developer code changes and commits.


## Development workflow

1. At this point, you would have received a git url for your service. Clone the repository locally.
1. You will have a preloaded template depending on your service type & runtime that you have selected. DON'T MISS - [Click here & read more](https://github.com/tmobile/jazz-core/wiki/Understanding-Service-Types-and-Templates) to understand these templates before you start making changes to the code.
1. Once you understand where and what to change, start working on your code to implement your business logic and push the changes to a feature branch. Remember that you should always submit your changes to a feature branch; pushing changes to master branch will fail.
1. On pushing your changes to a feature branch, a deployment workflow kicks in automatically through Jenkins.
1. Monitor the [jenkins job](https://github.com/tmobile/jazz-core/wiki/Jazz-Framework-CI-CD-using-Jenkins#deploy-service---dev) to get the status of the deployment. The API Service dev url will be displayed in the Jenkins job logs.
1. Once you see expected results for your service (through the process described in #4 below) on the dev environment, you will have to submit a PR (Pull Request) to merge the changes to the master branch to deploy your changes to production. Read How to create a PR if you are new to creating Pull Requests.
1. After the code gets reviewed by your peers, they need to approve and merge the changes to master which kicks off a production deployment workflow through Jenkins. You can then monitor your job status in Jenkins as described in #4 below.
1. Note: [Production deployment workflow](https://github.com/tmobile/jazz-core/wiki/Jazz-Framework-CI-CD-using-Jenkins#deploy-service---stageproduction) contains an approval stage which requires manual intervention. You might need to closely monitor this workflow and click on approve during before production deployment stage. This approval stage is only active for 5 minutes and if the stage is not approved manually, workflow will fail. You may need to re deploy the service in this case. We are working on sending notifications through email/slack to notify you about this step but it is work in progress at this point of time. The API Service stage & prod urls will be displayed in the jenkins job logs.

## Monitoring Build & Deployment status for the service


You can find the Jenkins job post the installation setup. 

Search for your service name in this page. Find the status of your build/deployment job for the same by clicking on the git branch to which you have committed your changes.


You should be able to see one job per git branch, so that you can quickly check the status of your changes per branch.


***


![Jenkins Server post installation](https://github.com/tmobile/jazz-core/blob/master/wiki/images/Jenkins_at_installation_v1.png)


***


![Jenkins Jobs - Build Java API - stage, prod](https://github.com/tmobile/jazz-core/blob/master/wiki/images/Build_Java_Api_v1.PNG)


***

![Jenkins Jobs - Build Java API - dev](https://github.com/tmobile/jazz-core/blob/master/wiki/images/Build_Java_Api_Dev_v1.PNG)

