# Overview

Jazz Framework makes use of Jenkins to perform the Enterprise CI/CD DevOps jobs to deploy the Developer Services. First login into Jenkins Server using the user credentials (jenkinsadmin/jenkinsadmin).

* [Create Service](#create-service)
* [Deploy Service - Dev](#deploy-service---dev)
* [Deploy Service - Stage/Prod](#deploy-service---stageproduction)
* [Delete Service](#delete-service)


### Create-Service

As soon as the user clicks on "Submit" button in the Jazz-UI Create service screen, this "create-service" job will be triggered in the Jenkins to

1. Checkout the Service's Template and massage the content
1. Then create a repository in BitBucket
1. Checks-in the files into the repository
1. Creates a WebHook to trigger the Build Jobs.

![Jazz Jenkins Create Service Job](https://github.com/tmobile/jazz-core/blob/master/wiki/images/Jenkins_Create_Service.jpg)

Meanwhile the Service catalog will display the service name in its listing page in the JazzUI (with status Creating). Once Service creation Jenkins Job completes the status will be changed to Active.

### Deploy Service - Dev

Build-Java-Api service the main CI/CD job that builds and deploys the Service into the AWS Platform.

![Jenkins Build API Job](https://github.com/tmobile/jazz-core/blob/master/wiki/images/Jenkins_Build_API_Dev.jpg)

Note: Currently we support Java runtime only.

1. Checks out the Service's code base
1. Massage's the code properties files as need to deploy the Service
1. Builds the service code base (based on Java, NodeJS, Python build scripts)
1. Deploys of the service into DEV environment will commence
   * First deploys the service's Lambda service
   * Deploys the API Gateway service into the Framework's DEV API Gateway
   * Service's DEV API Gateway End Point URL will be printed/displayed in the Jenkins log.
     ![Service's DEV API Gateway End Point URL](https://github.com/tmobile/jazz-core/blob/master/wiki/images/Jenkins_Create_Service_Stage_API_URL.jpg)
     _**This Service DEV API End Point URL is to be used as Service URL.**_


### Deploy Service - Stage/Production

Build-Java-Api service the main CI/CD job that builds and deploys the Service into the AWS Platform.

![Jenkins Build API Job](https://github.com/tmobile/jazz-core/blob/master/wiki/images/Jenkins_Build_API.jpg)

Note: Currently we support Java runtime only.

1. Checks out the Service's code
1. Massage's the code properties files as need to deploy the Service
1. Builds the service code base (based on Java, NodeJS, Python build scripts)
1. Deploys of the service into Stage environment will commennce
   * First deploys the service's Lambda service
   * Deploys the API Gateway service into the Framework's Stating API Gateway
   * Service's Stage API Gateway End Point URL will be printed/displayed in the Jenkins log.
     ![Service's Stage API Gateway End Point URL](https://github.com/tmobile/jazz-core/blob/master/wiki/images/Jenkins_Create_Service_Stage_API_URL.jpg)
     _**This Service Stage API End Point URL is to be used as Service URL.**_

1. Production Deployment Stage

   **Approval Stage** Prompts/Waits for User input - whether to promote the code to production. 
   * If yes then the Service will be deployed to production. 
   * Follows the same process as Deployment of the service into Stage.
   * Once Production service is deployed the Production End Point URL will be printed/displayed in the Jenkins log.

     _**This Service Production API End Point URL is to be used as Service URL.**_

### Delete-Service

Delete Service Jenkins job will delete the service 

1. First the Service will be un-deployed from all environments (Dev/Stage/Production)
1. Service repository will be deleted in the BitBucket
1. Service will be removed from the Service Catalog.

![Jazz Delete Service Jenkins Job](https://github.com/tmobile/jazz-core/blob/master/wiki/images/Jenkins_Delete_Service.jpg)