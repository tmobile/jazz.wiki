# Overview
* [Introduction](https://github.com/tmobile/jazz/wiki#introduction)
* [Features](https://github.com/tmobile/jazz/wiki#high-level-features)
* [Installation and Setup](https://github.com/tmobile/jazz/wiki#installation-and-setup)
* [Documentation](https://github.com/tmobile/jazz/wiki#documentation)
* [Video Tutorials](https://github.com/tmobile/jazz/wiki#tutorials)
* [UI Automation Tests](https://github.com/tmobile/jazz/wiki#ui-automation-tests)

# Introduction
Jazz is an open source product that accelerates adoption of serverless architectures. Jazz helps your developers focus on code instead of managing infrastructure required for building and deploying your serverless applications.

# High Level Features

1. Create your serverless service within a couple of minutes!
    * Jazz helps your teams to quickly create serverless services (for example, API/Function/Static Website)  in minutes. Once created, service endpoints are available to use almost instantaneously.

2. Focus on your code!
    * Jazz bundles all the best practices into well-defined 'code templates' and pushes into a dedicated git repository.
    * Supports multiple programming languages: Java, Python, NodeJS.

3. Intuitive User Interface to make software development a lot more fun!
    * Create, view and manage your services using Jazz's simple yet powerful user interface.

4. CI/CD for serverless architectures - Solved!
    * Jazz comes with all the CI/CD hooks in place levaraging open source tools like Jenkins. In under a minute, developers changes are deployed without any additional setup.
    * CI/CD workflows come with other great goodies like automated code scan, code quality reports, unit testing etc. making Jazz enterprise ready!

5. Authentication & Security
    * Supports Plug-and-Play authentication service. Default stack works with AWS Cognito which can extended to support other auth services.
    * Streamlined security model where security controls are applied to all your serverless services automatically which makes your services compliant by default.

6. Logging
    * Supports Plug-and-Play logging service that can integrate with any log monitoring tool of your choice. Default installer works with ElasticSearch. Other extensions like Splunk are available under optional integrations.

# Installation and Setup
Please follow the instructions in [Jazz Installer](https://github.com/tmobile/jazz-installer/wiki)'s wiki.

# Documentation
Please refer to the following documentation for more details:

* [Service Development using Jazz](https://github.com/tmobile/jazz/wiki/Service-Development-using-Jazz)
* [Lifecycle of your Jazz service](https://github.com/tmobile/jazz/wiki/Lifecycle-of-your-Jazz-service)
* [Supported Service Types and Code Templates](https://github.com/tmobile/jazz/wiki/Supported-Service-Types-and-Code-Templates)

# Tutorials
#### Create an API 
<a href="http://www.youtube.com/watch?feature=player_embedded&v=CRhY0hVFueI" target="_blank"><img src="http://img.youtube.com/vi/CRhY0hVFueI/hqdefault.jpg" alt="" width="240" height="180" border="10" /></a>

#### Create a Static Website 
<a href="http://www.youtube.com/watch?feature=player_embedded&v=z0BcwY3Yk5E" target="_blank"><img src="http://img.youtube.com/vi/z0BcwY3Yk5E/hqdefault.jpg" alt="" width="240" height="180" border="10" /></a>

#### Developer Experience
<a href="http://www.youtube.com/watch?feature=player_embedded&v=6Kp1yxMjn1k" target="_blank"><img src="http://img.youtube.com/vi/6Kp1yxMjn1k/hqdefault.jpg" alt="" width="240" height="180" border="10" /></a>


# List of Jazz open source repositories
* [jazz](https://github.com/tmobile/jazz): Includes Microservices, CI/CD and code templates that power Jazz
* [jazz-installer](https://github.com/tmobile/jazz-installer): Installer for Jazz
* [jazz-content](https://github.com/tmobile/jazz-content): Static content for Jazz

# UI Automation Tests

Checkout the code from GitHub:                                               
[https://github.com/tmobile/jazz/tree/master/core/jazz_ui](https://github.com/tmobile/jazz/tree/master/core/jazz_ui)

## Protractor Installation

1: Open command prompt and type "**npm install –g protractor**" and hit Enter.
Check the installation and version using "**Protractor --version.**"

2: Update the Web driver manager.

Note: The web driver manager is used for running the tests against the angular web application in a specific browser. After Protractor is installed, the web driver manager needs to be updated to the latest version. This can be done by running the following command in the command prompt.
**webdriver-manager update**

3: Start the web driver manager. This step will run the web driver manager in the background and will listen to any tests which run via protractor.
**Webdriver-manager start**

4: Install Node JS and set the "path" on ENV variable properly (which will be set automatically)

## Files Needed for the run

Protractor needs two files to run, a spec file and configuration file.          

1.	**Configuration file:** This File helps protractor to where the test files are placed (specs.js) and to talk with Selenium server (Selenium Address). Chrome is the default browser for Protractor.
2.	**Spec file:** This File contains the logic and locators to interact with the application.


To generate better reports, we use a package called   jasmine-spec-reporter .

## How to configure jasmine-spec-reporter

1.	Install jasmine-spec-reporter through the command:      
 **npm install jasmine-spec-reporter --save-dev**
2.	In the Protractor configuration file, import the package and configure the customizable options:

## Run the test:
Open the command prompt:
Execute the command:  **protractor protractor.conf.js**

Points to note:

Configuration.js file should contain the following credentials to run:      
  EMAIL_ID: 'Your mail id’   [ This is optional]     
        
  USER_NAME: ‘ Give Jazz Admin Username',         
  
  PASSWORD: ‘This should be Jazz Admin Password’,                 
  
  REG_USER_NAME: 'uname' + Date.now() + '@gmail.com',           
  
  REG_PASS_WORD: 'passcode123'  [We can give any values]          
   
  REG_CODE: 'jazz'            
  
  APPLN_URL: ‘This is the daily stack URL’        