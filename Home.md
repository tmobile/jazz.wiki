# Overview:
1. [Jazz open source serverless framework](https://github.com/tmobile/jazz-core/wiki#jazz-open-source-serverless-framework)
1. [Documentation](https://github.com/tmobile/jazz-core/wiki#documentation)
1. [Jazz Framework Installation and setup](https://github.com/tmobile/jazz-core/wiki#jazz-framework-installation-and-setup)

# Jazz open source serverless framework 
Jazz is a custom open source serverless framework to accelerate the adoption of serverless architectures for your applications. Jazz helps teams focus on business logic/code instead of managing infrastructure required for deploying their applications.

This product is from T-Mobile in collaboration with UST-Global.

1. Jazz helps your teams to quickly create serverless services
    * Creates SCM repository with well-defined code templates.
    * Supports multiple programming languages: Java (Coming soon - Python, NodeJs)
    * Deploy webhooks that triggers CI/CD workflows.
2. Built-in CI/CD to deploy your services in minutes
    * Commit hooks triggers workflows in build system (Jenkins)
    * 'CI/CD as code' using Jenkins pipelines
3. User authentication
    * Currently supports AWS Cognito for user authentication.
4. Logging
    * Collects logs from API Gateway & functions and pushes them to a centralized log repository.

# Jazz open source repositories:
1. [jazz-core](https://github.com/tmobile/jazz-core)
   Code for framework's core components.
1. [jazz-installer](https://github.com/tmobile/jazz-installer)
   Code for framework's installer.

# Documentation:
Please refer to the following documentation for more details about the framework:

1. [Getting Started with Service Development using Jazz](https://github.com/tmobile/jazz-core/wiki/Getting-Started-with-Service-Development-using-Serverless)
1. [Understanding development lifecycle for your service](https://github.com/tmobile/jazz-core/wiki/Understanding-development-lifecycle-for-your-service)
1. [Understanding Service Types and Templates](https://github.com/tmobile/jazz-core/wiki/Understanding-Service-Types-and-Templates)
1. [Log Handler Code snippets](https://github.com/tmobile/jazz-core/wiki/Log-Handler---Code-snippets)

# Jazz framework - Installation and Setup
Jazz framework's installation is simplified so that it is easy to deploy in your cloud (AWS). Please follow the instructions in README below.

[Jazz Installer Readme.md](https://github.com/tmobile/jazz-installer/blob/master/README.md)