# Overview
* [Introduction](https://github.com/tmobile/jazz/wiki#introduction)
* [Features](https://github.com/tmobile/jazz/wiki#high-level-features)
* [UI Overview](https://github.com/tmobile/jazz/wiki#ui-overview)
* [Installation](https://github.com/tmobile/jazz/wiki#installation)
* [Video Tutorials](https://github.com/tmobile/jazz/wiki#tutorials)

# Introduction
Jazz is an open source product that accelerates adoption of serverless architectures. Jazz helps your developers focus on code instead of managing infrastructure required for building and deploying your serverless applications. As of today, Jazz can be deployed to your AWS account using an automated [installer](https://github.com/tmobile/jazz-installer/wiki). Various managed services in AWS (shown below) are leveraged to deliver the Jazz developer experience.

![AWS](https://github.com/tmobile/jazz/blob/master/misc/jazz-deployed-in-aws.png)


# High Level Features

1. **Create your serverless service within a couple of minutes!**
    * Jazz helps your teams to quickly create serverless services in under a minute. Once created, service endpoints (if applicable) are available to use almost instantaneously.

2. **Focus on your code!**
    * Jazz bundles all the best practices into well-defined 'code templates' and pushes into a dedicated git repository.
    * Supports multiple programming languages: Java, Python, NodeJS, Go.

3. **Intuitive User Interface to make software development a lot more fun!**
    * Create, view, monitor and manage your services using Jazz's simple yet powerful user interface.

4. **CI/CD for serverless architectures - Solved!**
    * Jazz comes with all the CI/CD hooks in place leveraging open source tools like Jenkins. In under a minute, developers changes are deployed without any additional setup.
    * CI/CD workflow includes automated code scan, code quality reports, running tests, notifications etc. making Jazz enterprise ready from Day 1!

5. **One-Click Development Environments**
    * Environment management is not easy! New environment creation often takes days or even weeks. Jazz solves this pain point by automatically creating a new development environment for each git feature branch that a developer creates. This allows them to be more agile & effectively more productive instead of waiting for infrastructure or environment provisioning. Jazz takes care of deleting these environments once the branch gets deleted (if the developer chooses to delete the feature branch).

6. **Authentication, Security & Access Controls**
    * Supports Plug-and-Play authentication service. Default installation works with AWS Cognito which can be replaced with other authentication services that your enterprise needs.
    * Streamlined security model where security controls are applied to all your serverless services automatically which makes your services compliant by default.
    * Developers can apply various access controls on their services. They can centrally manage who gets access to their service, code & deploy to specific environments.

7. **Logging**
    * Supports Plug-and-Play logging service that can integrate with any log monitoring tool of your choice. Default installer works with ElasticSearch. Other extensions like Splunk are available under optional integrations.

8. **Multiple accounts/regions**
    * Every enterprise manages their infrastructure under more than one accounts. Jazz multi account/region [extension](https://github.com/tmobile/jazz/releases/tag/v1.16) allows you to add support for multiple accounts & regions to an existing Jazz environment. Developers can simply select the target account & region to deploy their serverless service.

# UI Overview
Jazz UI overview is available [here](https://github.com/tmobile/jazz/wiki/Jazz-UI-Overview).

# Installation
Please follow the instructions in [Jazz Installer](https://github.com/tmobile/jazz-installer/wiki)'s wiki.

# Tutorials

#### Jazz Developer Experience (Version2018)
<a href="http://www.youtube.com/watch?feature=player_embedded&v=6Kp1yxMjn1k" target="_blank"><img src="http://img.youtube.com/vi/6Kp1yxMjn1k/hqdefault.jpg" alt="" width="240" height="180" border="10" /></a>

#### Jazz Developer Experience (Version2019)
<a href="http://www.youtube.com/watch?feature=player_embedded&v=KZxvqTZiUQI" target="_blank"><img src="http://img.youtube.com/vi/KZxvqTZiUQI/hqdefault.jpg" alt="" width="240" height="180" border="10" /></a>

#### Create a serverless API 
<a href="http://www.youtube.com/watch?feature=player_embedded&v=CRhY0hVFueI" target="_blank"><img src="http://img.youtube.com/vi/CRhY0hVFueI/hqdefault.jpg" alt="" width="240" height="180" border="10" /></a>

#### Create a serverless API using Apigee as API gateway
<a href="http://www.youtube.com/watch?feature=player_embedded&v=foOjGP6Sqgg" target="_blank"><img src="http://img.youtube.com/vi/foOjGP6Sqgg/hqdefault.jpg" alt="" width="240" height="180" border="10" /></a>

#### Create a Static Website 
<a href="http://www.youtube.com/watch?feature=player_embedded&v=z0BcwY3Yk5E" target="_blank"><img src="http://img.youtube.com/vi/z0BcwY3Yk5E/hqdefault.jpg" alt="" width="240" height="180" border="10" /></a>


# List of Jazz open source repositories
* [jazz](https://github.com/tmobile/jazz): Includes core Microservices, UI, CI/CD workflow definitions & code templates that power Jazz.
* [jazz-installer](https://github.com/tmobile/jazz-installer): Installer for Jazz
* [jazz-content](https://github.com/tmobile/jazz-content): Static content for Jazz