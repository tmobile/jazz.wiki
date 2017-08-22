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


