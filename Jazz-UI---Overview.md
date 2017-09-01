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
* For this developer preview, user credentials required for you to login into Jazz UI are created in AWS Cognito.
* Default user created during installation is as follows
    Username: _jazzuser_
    Password: _Welcome@2Jazz_
    (Please remember username/password are case sensitive)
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

User can create a service of the following service types - APIs, Functions (coming soon) and Static Websites (coming soon). Please refer to [Getting Started with Service Development using Serverless](https://github.com/tmobile/jazz-core/wiki/Getting-Started-with-Service-Development-using-Serverless) for more details.


![Create Service - Jazz Developer API Service](https://github.com/tmobile/jazz-core/blob/master/wiki/images/JazzUI_CreateService.JPG)

Steps to create a new service:

1) Choose the type of service you want to create: API, Lambda (function), Website (we currently support only API; Lambda and website are coming soon)

2) Choose the platform (we currently support only AWS)

3) Choose the runtime: nodejs, java, python (we currently support only java; nodjs and python are coming soon)

4) Provide service name

5) Provide domain name

6) Jazz checks if any service is already available with the given combination of domain & service. A new service is allowed to be created only when they are available.

7) Click on 'Submit' button to create your service!

8) Once the service is successfully created, click on close button and the screen returns to service catalog page. The service will be listed soon, if it does not get displayed then please refresh the page.

  Note: For the new service, Jazz

  * creates a new repository in BitBucket

  * will deploy the service into stage environment automatically using the CI/CD workflow within Jenkins.

  * Please refer to [Jazz-Framework-CI-CD-using-Jenkins](https://github.com/tmobile/jazz-core/wiki/Jazz-Framework-CI-CD-using-Jenkins#create-service) to know more on how Jenkins orchestrates the deployment of these services.

## View Service Details

From the service catalog page, please click on the link on a service of interest which would take you to the service detail page as shown below:

![Jazz UI - View Service Details](https://github.com/tmobile/jazz-core/blob/master/wiki/images/JazzUI_ViewService.JPG)

Service details page  provides the details of the service. Most importantly, service's BitBucket repository URL is provided for reference.

## Delete Service 

* To delete a service, click the button "Delete Service" on the service details page. Please provide the service name again in the popup as shown below to confirm the deletion:

![Delete Service Confirmation](https://github.com/tmobile/jazz-core/blob/master/wiki/images/JazzUI_DeleteService_Confirmation.JPG)

* Delete button will be enabled after you provide the service name in the textbox.

* Click on Delete button to delete the service.

* Service deletion will take few minutes and the status of the service will be changed to reflect the current state of the service. 

Please refer to [Jazz-Framework-CI-CD-using-Jenkins](https://github.com/tmobile/jazz-core/wiki/Jazz-Framework-CI-CD-using-Jenkins#delete-service) to know more on how Jenkins orchestrates the deletion of these services.