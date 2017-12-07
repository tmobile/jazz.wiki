# Lifecycle of your Jazz service

This document details the lifecycle of your Jazz services from creation to deployment to different  environments.

* [Overview](https://github.com/tmobile/jazz-core/wiki/Understanding-development-lifecycle-for-your-service#overview)
* [Workflow for API Deployment](https://github.com/tmobile/jazz-core/wiki/Understanding-development-lifecycle-for-your-service#workflow-for-api-deployment)
* [Workflow for Lambda Deployment](https://github.com/tmobile/jazz-core/wiki/Understanding-development-lifecycle-for-your-service#workflow-for-lambda-deployment)
* [Workflow for Website Deployment ](https://github.com/tmobile/jazz-core/wiki/Understanding-development-lifecycle-for-your-service#workflow-for-website-deployment)

## Overview

1. Create your service using the self-service portal. Your service details page will have a link to the repo that comes preloaded with the appropriate service template.
1. You are now ready to make changes to your code.

     * handler file has the service logic
     * deployment-env.yml has the service & deployment related configurations
     * swagger.json has the API specifications (for service type API)

1. Once you are ready with your code changes, commit to feature/bugfix branch to trigger deployment as explained in the workflow diagram below. Remember that code changes made to master branch directly will be rejected.
1. This triggers a Jenkins pipeline job that does the CI/CD for your service in development environment.
1. On successful deployment, service owner gets an email with the service endpoints. For lambda service, you will receive the ARN. 
1. When the service owner wants to move their branch code to master, they would raise a pull request. Merge event to the master branch will trigger similar CI/CD workflow that deploys your service to production environment.


## Workflow for API Deployment

![API Deployment](https://github.com/tmobile/jazz-core/blob/master/wiki/images/APIDeploy_Workflow.jpg)

## Workflow for Lambda Deployment

![LambdaDeployemnt](https://github.com/tmobile/jazz-core/blob/master/wiki/images/LambdaDeploy_Workflow.jpg)

## Workflow for Website Deployment

![WebSiteDeployment](https://github.com/tmobile/jazz-core/blob/master/wiki/images/WebSiteDeploy_Workflow.jpg)
