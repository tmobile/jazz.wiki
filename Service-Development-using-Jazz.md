# Overview

You can start creating your service using the Jazz UI. If you haven't already, install the Jazz framework by following instructions [here](https://github.com/tmobile/jazz-installer/wiki). A quick overview on the Jazz UI is available [here](https://github.com/tmobile/jazz/wiki/Jazz-UI-Overview).

* [Service Types](#service-types)
* [Service Creation](#request-for-service-creation)
* [Development Workflow](#development-workflow)
* [Service Deletion](#service-deletion)
* [Monitoring Build & Deployment status for the service](#monitoring-build--deployment-status-for-the-service)

## Service Types

Today, you can create services of the following types using Jazz.

* RESTful APIs
* Functions (example: AWS Lambda)
* Static Websites

We plan to support custom application templates leveraging commonly used frameworks like [serverless](https://github.com/serverless/serverless) & [aws sam](https://github.com/awslabs/serverless-application-model) very soon!

## Service Creation

Refer [wiki](https://github.com/tmobile/jazz/wiki/Jazz-UI-Overview#create-service) that explains how you can create a new service using Jazz UI.

## Development Workflow

* Once your service is created, you will find a link to the service (git) repository in service overview page.
* Clone the service repository.
* You will have a preloaded code template depending on your service type & runtime that you have selected.
* Take time & go through the template! Once you understand where and what to change, start working on your code to implement your business logic and push the changes to a feature branch. As a best practice, you should always push your changes to a feature branch. Jazz, by default, rejects any direct code push to `master` branch.
* On pushing your changes to a feature branch, a deployment workflow kicks in automatically through Jenkins that builds, deploys and notifies user with the deployment.
* In Jazz UI, 'Deployments' section under a particular environment will reflect the deployment status. With a simple button click, you can retry a deployment if it fails for any reason.
* Once deployment is successful, Jazz UI should show the service endpoint in the particular 'Environment' View. Remember that Jazz creates a dedicated development environment per branch!  Once you see expected results for your service (say, your endpoint works!) on the development environment, you will have to submit a PR (Pull Request) to merge the changes to the master branch to deploy your changes to production.

## Service Deletion

To delete a service -

* In Jazz UI's service list page, locate your service and click on it to [view service details](https://github.com/tmobile/jazz-core/wiki/Jazz-UI-Overview#service-details).
* [Delete the Service](https://github.com/tmobile/jazz-core/wiki/Jazz-UI-Overview#delete-service) by clicking on the 'Delete Service' button.
* Jazz will kickoff a workflow that will delete the deployed service (all environments). It will also delete the code repository of the service.

## Monitoring Build & Deployment status for the service

You can view the deployment status using Jazz UI in 'Deployments' view for each environment. If required, you will be able to go to underlying jenkins job by clicking job id for a specific deployment in 'Deployments' view. You will also get email notifications (and/or Slack notifications if Slack is enabled by Jazz admin) related to each service deployment.

### Jenkins Job View - Deployment to Production Environment

![Jenkins Job - Production Environment](https://github.com/tmobile/jazz-core/blob/master/misc/wiki/images/Jenkins_Build_Pack_Lambda_v1.jpg)

### Jenkins Job View - Deployment to a Development Environment

![Jenkins Job - Development Environment](https://github.com/tmobile/jazz-core/blob/master/misc/wiki/images/Jenkins_Build_Pack_Lambda_Dev_v1.png)

