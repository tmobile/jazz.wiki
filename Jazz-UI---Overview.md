# Jazz Framework - Web Application

## Overview

Jazz Framework's Web Application provides User Interface which displays the Services Catalog (lists of "Developer API Services") that were create, deployed using the Framework's Create API service User Interface.

* [Home Page](#home-page)
* [Services Catalog - listings page](#services-catalog-page)
* [Create Service](#create-service-developer-api-service-page)
* [View Service Details](#view-service-details)
* [Delete Service](#delete-service)


Note: 
* Post Installation - the settings.txt file contains the AWS Cloud Front URL for the Jazz Framework - Web Application. 
* The Web Application's user are created in AWS Cognito and Jazz Framework administrators can add more users as needed.
* Default user created during installation is as follows

    Username: jazzuser

    Password: Welcome@2Jazz

    (Please remember username/password are case sensitive)

* Please refer to [Jazz-Framework-CI-CD-using-Jenkins](https://github.com/tmobile/jazz-core/wiki/Jazz-Framework-CI-CD-using-Jenkins) to know more on how Jenkins JOBs orchestrates the deployment of the Developer Services.


## Home Page

Jazz Web Application home page is as follows:

![Jazz UI Home Page](https://github.com/tmobile/jazz-core/blob/master/wiki/images/JazzUI_LandingPage.JPG)

User would need to login first to view the Developer API Services catalog. For which user has to click on Login button and login using the above mentioned user credentials.


## Services Catalog Page

After successful Login - user is routed to the Landing page (Services Catalog page) as shown below:
* Shows the list of API Services that were created using this Framework
* User could view the details of the service by clicking on the "service name" link
* User can create new services by clicking on the "Create Service" button

![Jazz Developer API Services Catalog](https://github.com/tmobile/jazz-core/blob/master/wiki/images/JazzUI_ServicesCatalog.JPG)


## Create Service (Developer API Service) Page

To Create a new Developer API service - please click on "Create Service" button.

User can create a combination of API Services, Lambda functions and a Web Application. Please refer to [Getting Started with Service Development using Serverless](https://github.com/tmobile/jazz-core/wiki/Getting-Started-with-Service-Development-using-Serverless) for more details.


![Create Service - Jazz Developer API Service](https://github.com/tmobile/jazz-core/blob/master/wiki/images/JazzUI_CreateService.JPG)

Steps to create a Developer API Service

1) Choose the type of service you want to create: API, Lambda, WebSite 

     Note: we currently support API. (Lambda and WebSite are coming soon.)

2) Choose the platform (currently we support only AWS)

3) Choose the runtime: NodeJS, Java, Python

     Note: we currently support Java. (NodeJS/Python are coming soon.)

4) Provide Service Name

5) Provide Domain Name

   Jazz Framework checks if any service is already available with Domain+Service name combination.

   Once a unique service name is provided - the submit button will be enabled.

6) Finally click on submit button to create the service of interest.

   Click on close button and the screen returns to Service Catalog listing page. The service will be listed soon, if it does not get displayed then please refresh the listings page.

  Note: For the new Service, the Framework 

  * will create a new Repository in BitBucket with the DomainName+ServiceName and

  * will deploy the Service into Stage environment automatically using the Enterprise CI/CD process using Jenkins Job.

  * Please refer to [Jazz-Framework-CI-CD-using-Jenkins](https://github.com/tmobile/jazz-core/wiki/Jazz-Framework-CI-CD-using-Jenkins#create-service) to know more on how Jenkins JOBs orchestrates the deployment of the Developer Services.

## View Service Details

From the Services catalog listing page, please click on the link on "Service Name" of interest which will display the Service's details page as shown below:

![Jazz UI - View Service Details](https://github.com/tmobile/jazz-core/blob/master/wiki/images/JazzUI_ViewService.JPG)

The Jazz UI - View Service Details - provides the details of the Service of interest. Most importantly the Service's BitBucket repository URL is provided for reference.

Please refer to Jazz BitBucket Code Repository for more details of a repository.

## Delete Service 

From the Service's details page, please click on the button on "Delete Service" to delete the displayed service and a popup screen comes up to confirm the deletion of the service, as shown below:

![Delete Service Confirmation](https://github.com/tmobile/jazz-core/blob/master/wiki/images/JazzUI_DeleteService_Confirmation.JPG)

Delete Button will be enabled after provide the service name in the textbox.

Finally click on Delete button to delete the service.

The Service deletion will take some time and the status of the service will be changed from Active to Deleting and once the service is removed - the service now will not be listed in the services catalog.

Please refer to [Jazz-Framework-CI-CD-using-Jenkins](https://github.com/tmobile/jazz-core/wiki/Jazz-Framework-CI-CD-using-Jenkins#delete-service) to know more on how Jenkins JOBs orchestrates the deployment of the Developer Services.