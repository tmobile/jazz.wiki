# Overview

Jazz Framework uses Jenkins as the CI/CD platform to deploy Jazz Services. Login into Jenkins Server using the credentials you provided during [setup](https://github.com/tmobile/jazz-installer/wiki/Jazz-Supported-Installations#installation---status). 

* [Create Service](#create-service)
* [Deploy Service - Dev](#deploy-service---dev)
* [Deploy Service - Stage/Prod](#deploy-service---stageproduction)
* [Delete Service](#delete-service)


### Create-Service

When user creates a new service, Jenkins "create-service" job is triggered for build and deployment. This job will: 

1. Checkout the corresponding {type}-template-{runtime} from Jazz. For example if the user creates API using nodejs the Jenkins job will checkout api-template-nodejs from your local installed repo. 
1. Create a new repository for your service.
1. Push the template files into the new repository.
1. Create a webHook to trigger builds when changes are made to this repo.

![Jazz Jenkins Create Service Job](https://github.com/tmobile/jazz-core/blob/master/wiki/images/Jenkins_Create_Service.jpg)

### Deploy Service

build-pack-{service-type} is the Jenkins job that is responsible for deploying the service type. For example for an API service _build-pack-api_ is triggered to build and deploy the API. This job will:

1. Check out the service's repository
1. Build the service (based on Java, NodeJS, Python build scripts)
1. Deploy the service to corresponding environment. For master branches it deploys to prod environment and non-master branches are deployed to a dev environment.
1. Email notification is sent to the service owner with status of the build and deploy step. On successful deployment, email contains details of endpoint for API and Website and ARN for lambda.

### Delete-Service

delete-service Jenkins job is responsible for deleting service of any type. As part of the delete workflow, the job will: 

1. Remove the service from all environments.
1. Delete the repository
1. Remove the service from the Jazz Service Catalog.