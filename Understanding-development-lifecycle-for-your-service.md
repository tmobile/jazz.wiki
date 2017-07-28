# Understanding development lifecycle for your service

This document details the life cycle of code for serverless services from development through various deployment stages and environments.

* [Overview](https://github.com/tmobile/jazz-core/wiki/Understanding-development-lifecycle-for-your-service#overview)
* [Workflow for API Deployment](https://github.com/tmobile/jazz-core/wiki/Understanding-development-lifecycle-for-your-service#workflow-for-api-deployment)
* [Workflow for Lambda Deployment](https://github.com/tmobile/jazz-core/wiki/Understanding-development-lifecycle-for-your-service#workflow-for-lambda-deployment-coming-soon) (Coming soon)
* [Workflow for Website Deployment ](https://github.com/tmobile/jazz-core/wiki/Understanding-development-lifecycle-for-your-service#workflow-for-website-deployment-coming-soon) (Coming soon)

## Overview

The following is a high-level overview of the development life-cycle:

1. Onboard your service using the self-service portal. You will receive a Bitbucket repo preloaded with the appropriate service template (as described here).
1. You are now ready to make changes to your code.

     * handler file has the service logic
     * deployment-env.yml has the service & deployment related configurations
     * swagger.json has the API specifications
1. Once you are ready with your code changes, commit to feature/bugfix branch to trigger deployment as explained in the workflow diagram below. Remember that code changes made to master branch directly will be rejected.
1. This triggers a Jenkins pipeline job that does the CI/CD for your service in development environment.
1. The pipeline job has multiple stages. Some of them are - Pre-build validation, Sanity tests, Test, Deploy & Documentation.
1. Predefined validation rules are run against the code to check any anomalies with configurations, API spec and other related deployment artifacts.
1. In the Sanity test stage, the committed code will be tested for syntactical errors. If the Sanity tests are passed, the job progresses to the deploy phase.
1. In the Deploy phase, the code is deployed to the contextual environment.
     * API importer is used to import the API spec into AWS API gateway and create the API endpoint.
     * Serverless framework is used to deploy the underlying lambda function code to AWS Lambda.
1. In the documentation phase, the Bootprint framework is used to transform the API spec into HTML which is then posted on the API spec site hosted on AWS S3.
1. Once the developer is convinced that the API is working according to the spec, he/she will raise a pull request in Bitbucket against the master branch and add appropriate reviewers.
1. When the admin reviews and merges the PR to the master branch. Merge event to the master branch will trigger similar CI/CD workflow that deploys your service/code/API to staging environment & eventually to production environment after approval by service owners. Manual approval is required for production deployment.


## Workflow for API Deployment

![API Deployment](https://github.com/tmobile/jazz-core/blob/master/wiki/images/APIDeploy_Workflow.jpg)

## Workflow for Lambda Deployment (Coming soon)

![LambdaDeployemnt](https://github.com/tmobile/jazz-core/blob/master/wiki/images/LambdaDeploy_Workflow.jpg)

## Workflow for Website Deployment (Coming soon)

![WebSiteDeployment](https://github.com/tmobile/jazz-core/blob/master/wiki/images/WebSiteDeploy_Workflow.jpg)
