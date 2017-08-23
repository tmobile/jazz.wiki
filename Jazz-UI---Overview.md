# Jazz Framework - Web Application

## Overview

Jazz Framework's Web Application provides User Interface which displays the Services Catalog (lists of "Developer API Services") that were create, deployed using the Framework's Create API service User Interface.

Note: 
* Post Installation - the settings.txt file contains the AWS Cloud Front URL for the Jazz Framework - Web Application. 
* The Web Application's user are created in AWS Cognito and Jazz Framework administrators can add more users as needed.
* Default user created during installation is as follows

    Username: jazzuser

    Password: Welcome@2Jazz

    (Please remember username/password are case sensitive)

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

     Note: we currently support API. Lambda and WebSite are coming soon.

2) Choose the platform (currently we support only AWS)

3) Choose the runtime: NodeJS, Java, Python

4) Provide Service Name

5) Provide Domain Name

   Jazz Framework checks if any service is already available with Domain+Service name combination.

   Once a unique service name is provided - the submit button will be enabled.

6) Finally click on submit button to create the service of interest.

   Click on close button and the screen returns to Service Catalog listing page. The service will be listed soon, if it does not get displayed then please refresh the listings page.

  Note: For the new Service, the Framework 
     * will create a new Repository in BitBucket with the DomainName+ServiceName and 
     * will deploy the Service into Stage environment automatically using the Enterprise CI/CD process using Jenkins Job.

## Enterprise CI/CD process (Jenkins Server)

Jazz Framework makes use of Jenkins to perform the Enterprise CI/CD DevOps jobs to deploy the Developer Services.

First login into Jenkins Server using the user credentials (as provided above).

### Create-Service

### Build-Java-Api Service

### Delete-Service

