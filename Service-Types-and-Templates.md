# Overview

* [Developing an API (Service type - API)](https://github.com/tmobile/jazz/wiki/Service-Types-and-Templates#developing-an-api-service-type---api)

     * Defining the API specification
     * Working with the Swagger Editor
     * Usage of basepath and path for longer URIs
     * Deployment Configuration file
     * Build Configurations
     * Writing Handlers
     * Components
     * Code Analysis and Validations
     * Application Logging
* [Developing a Lambda (Service type - Lambda)](https://github.com/tmobile/jazz/wiki/Service-Types-and-Templates#developing-a-lambda-service-type---lambda)
* [Developing Static Websites (Service type – Static website)] (https://github.com/tmobile/jazz/wiki/Service-Types-and-Templates#developing-static-websites-service-type--static-website)


Based on the type of service being developed the developer will be provided with one of the following templates as listed below. Each Service type
should be having a marker file at the root of the project (it would come as part of the template) which would help Jenkins trigger appropriate workflows
based on service types.

---------------------------------------------------------------------------------------------
| Service Types     | Runtime supported    | Main Configuration File |  API deployment file |
|-------------------|----------------------|-------------------------|----------------------|
| API               | NodeJs, Python, Java | deployment-env.yml      | swagger.json         |
| Lambda            | NodeJs, Python, Java | deployment-env.yml      | N/A                  |
| Static Website    | NA                   | deployment-env.yml      | N/A                  |
---------------------------------------------------------------------------------------------
 
## Developing an API (Service type - API)

### Defining the API specification

Developing an API starts with defining an API specification using Swagger conventions. The template provides a working sample version of the spec to start with, which defines all basic model definitions, mappings required for handling success and failure scenarios, request, response mapping templates, CORS header definitions for allowing Cross-site origin calls etc. Swagger spec can be developed in multiple formats like JSON or YAML, currently the templates provides one in a JSON format.

A sample version of the specification is available under the folder 'swagger'. Check out the below screenshot for the complete structure of templates for each run-time.

![API Specifications](https://github.com/tmobile/jazz-core/blob/master/wiki/images/APISpec.jpg)


Swagger provides an editor to visualize and make changes to swagger files, there is a hosted version available to use at Swagger Editor. Developer can load the swagger specification file from a local folder or import from a uri and there are options to auto generate client code in multiple platforms based on each team's specific requirement.

Please check out [Swagger Documentation](https://swagger.io/getting-started/) to learn more about swagger. 

[Click here ](https://github.com/tmobile/jazz-core/blob/master/wiki/swagger/swagger.json) for a sample version of specification that comes with template.

The sample swagger specification file provided with templates will be having place holders in it and the final file will be auto generated and updated
based on the deployment environment during the build & deploy process. From a developer point of view, the following are the key place holder fields
which are of interest. Ideally these fields should not be modified but developer is free to customize some fields for addressing special needs.

**{api_deployment_node_title}** - This is the title field in swagger and that will be replaced with 'service name' by default from the deployment-env configurations file.

**{api_host_name}** - The host field which is the endpoint where the API will be published. Each environment has different enpoint provided. This will be auto populated during the deployment workflow.

**{service_name}** – This is paths configuration and by default it will be replaced with 'service name' from the deployment-env configuration file.

**{lambda_function_name}** – The uri field which has the name of the lambda function being deployed. This will be auto populated during the deployment workflow.

Please find below the Swagger-Editor with the sample specification loaded. As you noticed the, the place-holders are replaced with actual values for
deployment.


#### Working with the Swagger Editor

Load the API in the editor to visualize the specifications:

Import/Export your Swagger file:


Generate Server code for your API:

Generate Client code for your API:


Test your API directly from Swagger editor:

#### Usage of basepath and path for longer URIs

If the service uses a simple resource path (as shown below), you can specify basepath & path in your swagger definition in a simple way as represented
below.

```
Required url = https://{PROD_API_KEY}.execute-api.{aws.region}.amazonaws.com/{env}/domain/service_name
```
```
basepath = /{env}  - which can take the values of dev=Dev Env, stg=Stage Env, prod=Production Env
```
```
domainpath = /domain  - Domain name specified at service creation
```
```
path = /service_name
```

#### Deployment Configuration file

The deployment configurations are stored in the deployment-env.yml file. This file contains the name of the service being built, the locations where the
service instances will run etc. There are configurations fields specific to the run-time where the code will be deployed. The following are key fields to
understand from a developer point of view.

```
[Fields]
```
```
service – The name of the API and which will also be the name of lambda function being deployed.
```
```
iamRoleARN** – This is the custom IAM role which should have all the required permissions to execute your service.
```
```
providerRuntime – The runtime whether nodejs, python or java
```
```
providerMemorySize – the memory size that should be allocated
```
```
providerTimeout – The timeout setting for the functions being deployed
```
```
Region – region where the API will be deployed
```
```
artifact – This is specific to java template. This should be same as the artifact name given in the pom.xml maven config file
```
```
mainClass – This is specific to Java template. This should be the name of the main Handler class.
```
**iamRoleARN - Your service will assume basic permissions that are required to execute in AWS environment. If you intend your service to do ANY
special actions in AWS (for example, get list of EC2 instances, send a message to SQS etc.), you have to create a custom IAM role with the desired
special permissions and add the ARN here. Since this is related to security in AWS, you may need to work with your AWS Admin team and have your
request approved & role created in your AWS account. Ensure that your role contains the following permissions by default. Not having these permissions might result in
deployment failure for your service.


### Test Driven Development (TDD)

Templates of both API and Lambda Service Types comes with a few sample unit test cases to leverage on (available in the 'test' folder) and which
enables TDD development. Developers are free to extend it and add more unit test cases based on their specific business scenarios. NodeJs uses
'mocha' with 'Chai' as the unit testing framework. Java uses JUnit and python 'py test.

All unit test cases will be run when the Job executes and throw errors if there is a failure in test cases. The logs can be accessed from the Jenkins
console output. A sample test case is given below:

```
Mocha framework uses a describe function to describe the
features we are developing and it encapsulate the test cases (or
expectations) in a function called 'it'. As you can see from the code
the 'it' function is similar to 'describe' except that's where we put all
the assertions. 'Chai' is the framework used for assertions. There
are other options as well and developer is free to use it.
```
```
Similarly you check out other templates for respective unit testing
conventions.
```
#### Code Analysis and Validations

The Jenkins Job will run a validation step at the beginning to validate the 'deployment-env.yml' file and 'swagger.json' for wrong or invalid configurations.
The Job will fail if there is an issue. The Jenkins console output will provide a description of the errors being thrown for analysis and troubleshooting.
From a development stand point, one needs to make sure that all required configurations are provided correctly and swagger.json file is correct and
there are no errors when opened in the swagger editor (except the place holder fields)

Based on the runtime, the process runs different tools for code analysis. For example, NodeJs runs 'JShintrc', Python runs 'pep' and Java runs
'checkstyle' for validation. Jenkins Job will fail with errors when there is an issue in the code.

You can check out for the complete Jenkins Workflow and life cycle for API at Serverless Services - Development LifeCycle

#### Application Logging

##### NodeJs


The Service or the function can contain logging statements for troubleshooting and further analysis. It can contain errors, informational logs or warnings
etc. AWS Lambda writes these logs to Cloudwatch, The logger utility varies with the platform. For example, Java templates uses the Log4j, NodeJs and
Python uses custom loggers in the templates. All templates are following a common format as below for logs despite the utility being used,

Format: {TIMESTAMP} {REQUEST_ID} {LOG_LEVEL} {CLASS/FUNCTION:LINE NUMBER} {LOG_MESSAGE}

For example:

#### 2017-04-07 00:01:39 5faf8e67-1b25-11e7-80c2-05b982578e1a INFO

#### RequestHandler:31 Hello! you have logged this message

### Developing a Lambda (Service type - Lambda)

The 'Service Type Lambda' has the same deployment process and template structure as the 'Service Type – API' except the service doesn't do the
deployment of swagger for API integration layer. So the template will not be having the 'swagger.json' file in it. All other configurations and process
explained above will be applicable for this service type as well. Check out the lambda template file structure for each run-time in the screenshot below.

```
NodeJS Python Java
```
After successful deployment, the Jenkins logs will output the 'ARN' of the Lambda function being deployed in the AWS console. You can check out for
the complete Jenkins Workflow and life cycle for Lambda at Serverless Services - Development LifeCycle

### Developing Static Websites (Service type – Static website)

The Static Website service provides a way to develop static contents in html, deploy it to AWS through the same Jenkins CI/CD process. The workflow
takes care of uploading the files/resources to S3 buckets, configure Cloud Front distributions and other related configurations. The static website
template provides the below files to give a kick start.

deployment-env.yml - which has the name of the website to be deployed
'app' – This is the web folder which has all the static content in it. Usually it will have html, style sheets files, images, font etc. The 'app' root should be
having an index.html file that would be the home page of your website.

Check out the complete file structure below:


```
web structure app folder structure
```
You can check out for the complete Jenkins Workflow and life cycle for Website at Serverless Services - Development LifeCycle

## References

```
Getting Started with Service Development using Serverless Framework
Serverless Services - Development LifeCycle
```

