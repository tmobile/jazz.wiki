## Overview

Users can now create their own Serverless Applications (CUSTOM) using the Jazz platform. CUSTOM Application is a collection of events, functions and resources needed for your application under a single service which was not supported earlier. This empowers the developer to develop complex applications spanning across multiple APIs, Functions and Resources.

* [Supported Resources](#supported-resources)
* [Supported Event Sources](#supported-event-sources)
* [Application Definition](#application-definition)
* [ARN Templates](#arn-templates)
* [Logs and Metrics Filter](#logs-and-metrics-filter)
* [Links to Example Application Definitions](#links-to-example-application-definitions)
* [Additional NOTES](#additional-notes)
* [Upcoming Features](#upcoming-features)

## Supported Resources
1. Dynamo DB
1. API Gateway
1. Lambda Function
1. S3
1. Cloud Front
1. SQS
1. Kinesis
1. IAM
1. Cloud Watch

## Supported Event Sources
1. Schedule - Cron
1. Schedule - Rate
1. Kinesis Streams
1. Dynamo DB Streams
1. SQS Events
1. S3 Events

## Application Definition

![Application Definition](https://raw.githubusercontent.com/tmobile/jazz/master/misc/wiki/images/sls-app-create-service-application-definition-custom.png)

### Create Service
#### Part 1: Service Type
![Jazz UI - CUSTOM Create Service 1 of 5](https://raw.githubusercontent.com/tmobile/jazz/master/misc/wiki/images/sls-app-create-service-1.png)
#### Part 2: Service Runtime
![Jazz UI - CUSTOM Create Service 2 of 5](https://raw.githubusercontent.com/tmobile/jazz/master/misc/wiki/images/sls-app-create-service-2.png)
#### Part 3: Service Details
![Jazz UI - CUSTOM Create Service 3 of 5](https://raw.githubusercontent.com/tmobile/jazz/master/misc/wiki/images/sls-app-create-service-3.png)
#### Part 4: Application Definition (Default)
![Jazz UI - CUSTOM Create Service 4 of 5](https://raw.githubusercontent.com/tmobile/jazz/master/misc/wiki/images/sls-app-create-service-4.png)
#### Part 5: Application Definition (User Specified)
![Jazz UI - CUSTOM Create Service 5 of 5](https://raw.githubusercontent.com/tmobile/jazz/master/misc/wiki/images/sls-app-create-service-5.png)

### List Service
![Jazz UI - CUSTOM List Services](https://raw.githubusercontent.com/tmobile/jazz/master/misc/wiki/images/sls-app-list-services.png)

### Edit Service
#### Part 1: Environment Application Definition
![Jazz UI - CUSTOM Edit Application Definition 1 of 2](https://raw.githubusercontent.com/tmobile/jazz/master/misc/wiki/images/sls-app-edit-service-application-definition.png)
#### Part 2: Edit Environment Application Definition
![Jazz UI - CUSTOM Edit Application Definition 2 of 2](https://raw.githubusercontent.com/tmobile/jazz/master/misc/wiki/images/sls-app-edit-service-application-definition-2.png)

## ARN Templates
![ARN Templates for supported Resources in whitelist.yml](https://raw.githubusercontent.com/tmobile/jazz/master/misc/wiki/images/sls-app-arn-for-resources-in-whitelist-yml.png)

## Logs and Metrics Filter
### Logs Filter
![Logs Filter](https://raw.githubusercontent.com/tmobile/jazz/master/misc/wiki/images/sls-app-logs-filter.png)
### Metrics Filter
![Metrics Filter](https://raw.githubusercontent.com/tmobile/jazz/master/misc/wiki/images/sls-app-metrics-filter.png)

## Links to Example Application Definitions
See [Serverless Examples](https://github.com/serverless/examples).

## Additional NOTES
* Make sure that your Application Definition conforms to the Supported Resources and Event Sources constraint.
* Application Definition specified by updating environment will override the Application Definition specified during service creation.
* application.yml file with user specified Application Definition in the Code Base of respective environment will override the Application Definition specified in the environment or service.
* Please NOTE the service definition for the serverless.yml files in the Serverless Examples will COME from Jazz Framework and SHOULD NOT be specified by the user. The following block will be specified by Jazz:

`service: namespace-service-name`

`frameworkVersion: ">=1.1.0 <2.0.0"`

## Upcoming Features
* More Robust Template Validation
