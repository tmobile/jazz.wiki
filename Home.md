# Overview:
1. [Introduction - Jazz open source serverless framework](https://github.com/tmobile/jazz-core/wiki#jazz-open-source-serverless-framework)
1. [Documentation](https://github.com/tmobile/jazz-core/wiki#documentation)
1. [Installation and Setup](https://github.com/tmobile/jazz-core/wiki#installation-and-setup)

# Introduction - Jazz open source serverless framework 
Jazz is a custom open source serverless framework to accelerate the adoption of serverless architectures for your applications. Jazz helps teams focus on business logic/code instead of managing infrastructure required for deploying their applications.

This product is from T-Mobile in collaboration with UST-Global.

1. Jazz helps your teams to quickly create serverless services!
    * Create your first API/Function/Static Website within couple of minutes. You can avoid following complex instructions provided by cloud provider(s) to create a simple API! Instead, use your time for adding more awesomeness to your code/application
2. Focus on your code!
    * Jazz bundles all the best practices into well-defined 'code templates' and pushes into your SCM tool like bitbucket so that you can avoid starting from scratch all over again
    * Supports multiple programming languages: Java, Python, NodeJS (C# is coming soon)
    * Deploys webhooks into your code repositories that triggers CI/CD workflows.
2. Built-in CI/CD to deploy your services in minutes
    * Commit hooks triggers workflows in build system (Jenkins)
    * 'CI/CD as code' using Jenkins pipelines
    * Deploy your code changes to Production in minutes
3. User authentication & Security
    * PlugnPlay authentication model, current installer uses AWS Cognito for user authentication.
    * Streamlined security model so that you won't miss adding security controls to your services.
4. Logging
    * Collects logs from several serverless services from cloud providers and pushes them to a centralized log repository (like Elasticsearch).
5. Plug n Play
    * Easily plug new components and integration points as per your enterprise requirements. Want to replace Elasticsearch with Splunk for log monitoring? It is as easy as updating the micro service [logs API](https://github.com/tmobile/jazz/tree/master/platform_logs).


# Documentation:
Please refer to the following documentation for more details about the framework:

1. [Getting Started with Service Development using Jazz](https://github.com/tmobile/jazz-core/wiki/Getting-Started-with-Service-Development-using-Serverless)
1. [Understanding development lifecycle for your service](https://github.com/tmobile/jazz-core/wiki/Understanding-development-lifecycle-for-your-service)
1. [Understanding Service Types and Templates](https://github.com/tmobile/jazz-core/wiki/Understanding-Service-Types-and-Templates)
1. [Log Handler Code snippets](https://github.com/tmobile/jazz-core/wiki/Log-Handler---Code-snippets)

# Installation and Setup
Jazz framework's installation is simplified so that it is easy to deploy in your cloud (AWS). Please follow the instructions in README below.

[Jazz Installer Readme.md](https://github.com/tmobile/jazz-installer/blob/master/README.md)


# Jazz open source repositories:
1. [jazz-core](https://github.com/tmobile/jazz-core)
   Code for framework's core components.
1. [jazz-installer](https://github.com/tmobile/jazz-installer)
   Code for framework's installer.