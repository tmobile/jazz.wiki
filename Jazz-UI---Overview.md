# Jazz - UI

## Overview

Jazz framework's web application provides user interface for service creation & management. 

* [Home Page](#home-page)
* [Service Catalog](#service-catalog)
* [Create Service](#create-service)
* [View Service Details](#view-service-details)
* [Delete Service](#delete-service)


Note: 
* Post Installation - Once the installation is complete, url to Jazz UI can be found in settings.txt (Look for AWS Cloud Front URL) 
* User credentials required for you to login into Jazz UI are created in AWS Cognito.
* User name and password for login would have been made available during [setup](https://github.com/tmobile/jazz-installer/wiki/Jazz-Supported-Installations#installation---status).
* Please refer to [Jazz-Framework-CI-CD-using-Jenkins](https://github.com/tmobile/jazz-core/wiki/Jazz-Framework-CI-CD-using-Jenkins) to more about workflows behind service creation/deletion/deployments.


## Home Page

Jazz UI - Home Page:

![Jazz UI Home Page](https://github.com/tmobile/jazz-core/blob/master/wiki/images/JazzUI_LandingPage.JPG)

Please login using the credentials provided above. After successful login, you will see the the dashboard page with service catalog.


## Service Catalog

After successful Login - user is taken to the dashboard (services catalog) as shown below:
* Shows the list of services that were created using this framework
* User can view the details of the service by clicking on the "service name" link
* User can create new services by clicking on the "Create Service" button

![Jazz Developer API Services Catalog](https://github.com/tmobile/jazz-core/blob/master/wiki/images/JazzUI_ServicesCatalog.JPG)


## Create Service

To create a new service - please click on "Create Service" button.

User can create a service of the following service types - APIs, Functions and Static Websites. Please refer to [Getting Started with Service Development using Serverless](https://github.com/tmobile/jazz-core/wiki/Getting-Started-with-Service-Development-using-Serverless) for more details.


![Create Service - Jazz Developer API Service](https://github.com/tmobile/jazz-core/blob/master/wiki/images/JazzUI_CreateService.JPG)

Steps to create a new service:

1) Choose the type of service you want to create: API, Lambda (function), Website

2) Choose the platform (we currently support only AWS)

3) Choose the runtime: nodejs, java or python

4) Provide service name

5) Provide namespace

6) Jazz checks if any service is already available with the given combination of namespace & service. A new service is allowed to be created only when it is available.

7) Click on 'Submit' button to create your service!

8) Once the service is successfully created, click on "Done" button and the screen returns to service catalog page where you would see your new service.

  Note: For a new service, Jazz

  * creates a new repository in BitBucket

  * will deploy the service into the environment automatically using the CI/CD workflow in Jenkins.

  * Please refer to [Jazz-Framework-CI-CD-using-Jenkins](https://github.com/tmobile/jazz-core/wiki/Jazz-Framework-CI-CD-using-Jenkins#create-service) to know more on how Jenkins orchestrates the deployment of these services.

## View Service Details

From the service catalog page, please click on the service which would take you to the service details page as shown below:

![Jazz UI - View Service Details](https://github.com/tmobile/jazz-core/blob/master/wiki/images/JazzUI_ViewService.JPG)

Service details page provides the details of the service. You will find a link to the repository where the template files are available for further development.

## Delete Service 

* To delete a service, click the button "Delete Service" on the service details page. Please confirm the service name in the popup as shown below to confirm deletion:

![Delete Service Confirmation](https://github.com/tmobile/jazz-core/blob/master/wiki/images/JazzUI_DeleteService_Confirmation.JPG)

* Delete button will be enabled after you provide the service name in the textbox.

* Click on Delete button to delete the service.

* Service deletion will take few minutes and the status of the service will be changed to reflect the current state of the service. 

Please refer to [Jazz-Framework-CI-CD-using-Jenkins](https://github.com/tmobile/jazz-core/wiki/Jazz-Framework-CI-CD-using-Jenkins#delete-service) to know more on how Jenkins orchestrates the deletion of these services.