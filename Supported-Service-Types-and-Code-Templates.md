# Overview

* [Developing an API (Service type - API)](https://github.com/tmobile/jazz/wiki/Service-Types-and-Templates#developing-an-api-service-type--api)
    * Defining the API specification
    * Deployment Configuration file
    * Test Driven Development (TDD)
    * Code Analysis and Validations
    * Application Logging

* [Developing a Function (Service type - Function)](https://github.com/tmobile/jazz/wiki/Service-Types-and-Templates#developing-a-function-service-type--function)

* [Developing a Static Website (Service type – Website)](https://github.com/tmobile/jazz/wiki/Service-Types-and-Templates#developing-static-websites-service-type--website)


Based on the type of service being developed the developer will be provided with one of the following templates as listed below. Each Service type should be having a marker file at the root of the project (it would come as part of the template) which would help Jenkins trigger appropriate workflows
based on service types.

---------------------------------------------------------------------------------------------
| Service Type      | Runtime              | Jazz Configuration File |  API specification   |
|-------------------|----------------------|-------------------------|----------------------|
| API               | NodeJs, Python, Java | deployment-env.yml      | swagger.json         |
| Funtion           | NodeJs, Python, Java | deployment-env.yml      | N/A                  |
| Website    | NA                   | deployment-env.yml      | N/A                  |
---------------------------------------------------------------------------------------------
 
## Developing an API (Service type - API)

### Defining the API specification

Developing an API starts with defining an API specification using swagger. The template provides a working sample version of a swagger spec to start with, which defines all basic model definitions, mappings required for handling success and failure scenarios, request, response mapping templates, CORS header definitions for allowing Cross-site origin calls etc. swagger spec can be developed in multiple formats like JSON or YAML, currently the templates provides one in a JSON format.

A sample version of the specification is available under the folder 'swagger'. Check out the below screenshot for the complete structure of templates for each runtime.

![API Specifications](https://github.com/tmobile/jazz/blob/master/misc/wiki/images/APISpec.jpg)

Swagger provides an editor to visualize and make changes to swagger files, there is a hosted version available to use at Swagger Editor. Developer can load the swagger specification file from a local folder or import from a uri and there are options to auto generate client code in multiple platforms based on each team's specific requirement.

Please check out [Swagger Documentation](https://swagger.io/getting-started/) to learn more about swagger. 

[Click here ](https://github.com/tmobile/jazz/blob/master/misc/wiki/swagger/swagger.json) for a sample version of specification that comes with template.

The sample swagger specification file provided with templates will be having place holders in it and the final file will be auto generated and updated based on the deployment environment during the build & deploy process. From a developer point of view, the following are the key place holder fields which are of interest. Ideally these fields should not be modified but developer is free to customize some fields for addressing special needs.

* **{api_deployment_node_title}** - This is the title field in swagger and that will be replaced with 'service name' by default from the deployment-env configurations file.

* **{api_host_name}** - The host field which is the endpoint where the API will be published. Each environment has different enpoint provided. This will be auto populated during the deployment workflow.

* **{service_name}** – This is paths configuration and by default it will be replaced with 'service name' from the deployment-env configuration file.

* **{lambda_function_name}** – The uri field which has the name of the lambda function being deployed. This will be auto populated during the deployment workflow.

### Deployment Configuration file

The deployment configurations are stored in the deployment-env.yml file. This file contains the name of the service being built, the locations where the service instances will run etc. There are configurations fields specific to the run-time where the code will be deployed. The following are key fields to understand from a developer point of view.

```
service – Name of service
```
```
providerRuntime – Runtime for your service: nodejs, python or java
```
```
providerMemorySize –  Memory size that want Jazz to allocate to your API (underlying function)
```
```
providerTimeout –  Timeout setting for the function being deployed
```
```
region – region where the API will be deployed
```
```
artifact – (Specific to java template) Should be same as the artifact name given in the maven config file,pom.xml
```
```
mainClass – (Specific to java template) Should be the name of the main Handler class.
```
```
iamRoleARN - Your service will assume basic permissions that are required to execute in AWS environment. If you intend your service to do any special actions in AWS (for example, get list of EC2 instances, send a message to SQS etc.), you have to create a custom IAM role with the desired permissions and add the ARN here.
```

### Test Driven Development (TDD)

Templates of both API and Function service types come with sample unit test cases (available in the 'test' folder) to enable TDD. Developers should extend it and add more unit test cases based on their specific business scenarios. NodeJs uses 'mocha' with 'chai' as the unit testing framework. Java uses JUnit and python uses pytest in Jazz environments.

All unit test cases will be run when the Job executes and throw errors if there is a failure in test cases. The logs can be accessed from the Jenkins console output. Mocha framework uses a describe function to describe the features we are developing and it encapsulate the test cases (or expectations) in a function called 'it'. As you can see from the code, the 'it' function is similar to 'describe' except that's where we put all the assertions. 'chai' is the framework used for assertions.

### Code Analysis and Validations

The Jenkins Job will run a validation step at the beginning to validate the 'deployment-env.yml' file and 'swagger.json' for wrong or invalid configurations. The Job will fail if there is an issue. The Jenkins console output will provide a description of the errors being thrown for analysis and troubleshooting.

From a development stand point, one needs to make sure that all required configurations are provided correctly and swagger.json file is correct and there are no errors when opened in the swagger editor (except the place holder fields)

Based on the runtime, the process runs different tools for code analysis. For example, NodeJs runs 'JShintrc', Python runs 'pep' and Java runs 'checkstyle' for validation. Jenkins Job will fail with errors when there is an issue in the code.

You can check out for the complete Jenkins Workflow and life cycle for API at Serverless Services - Development LifeCycle

### Application Logging

Functions can contain log statements for troubleshooting and further analysis. Developers log errors, informational logs or warnings etc. In AWS, lambda functions write these logs to Cloudwatch service which are then pushed to Jazz managed ElasticSearch service (or Splunk if enabled). Jazz templates contain runtime specific logger utilities. Java templates use  Log4j, NodeJs and Python services use custom loggers in the templates. All templates follow common logging format for Jazz to parse and push them to log engine.

Format: {TIMESTAMP} {REQUEST_ID} {LOG_LEVEL} {CLASS/FUNCTION:LINE NUMBER} {LOG_MESSAGE}

Example: 2017-04-07 00:01:39 5faf8e67-1b25-11e7-80c2-05b982578e1a INFO RequestHandler:31 Hello! you have logged this message

## Developing a Function (Service type - Function)

Service Type - Function has the same deployment process and template structure as the API services except the service doesn't do the deployment of swagger for API integration layer. So the template will not be having the 'swagger.json' file in it. All other configurations and process explained above will be applicable for this service type as well. 

After successful deployment, Jazz UI will display the endpoint (ARN) of the function (lambda).

## Developing Static Websites (Service type – Website)

The Static Website service provides Jazz developers a template to drop in static content. Jazz workflow takes care of uploading these resources to an S3 bucket, configure CloudFront distributions (if user opts in) and updates other related configurations. The static website template provides the below files.

```
deployment-env.yml: contains service id and other environment variables that Jazz needs.
```
```
app: folder that contains static content - html, css, js, images, font etc. This folder should contain index.html file that would be the home page of your website.
```