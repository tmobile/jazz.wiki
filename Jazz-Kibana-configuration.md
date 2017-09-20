# Jazz Kibana Configurations

Jazz uses Elastic search with Kibana to view the Jazz Applications logs.

## How to setup Jazz Kibana Indexes for Application Logs

1) In AWS Elastic Search search for your Jazz Frameworks stack's (which starts with the Stack name you provided).

2) Click on the Elastic Search (that has your stack name)

3) In the Elastic search landing page of your stack you would get this stack's Kibana home page link. Click on this link to enter Kibana page.

4) Generally the Jazz Installer will setup the indexes for you and in-case if it is not setup and you get a screen like below then follow the below setup steps to configure the applicationslogs:

![AWS Kibana landing page without Indexes](https://github.com/tmobile/jazz-core/blob/master/wiki/images/Kibana_Index_Pattern_sc1.JPG)

## Step to configure applicationlogs index in Kibana

1) Change the Index or Pattern

Under section "Index name or pattern" in the text box with default value "logstash-*", replace the default text with "applicationlogs"

![AWS Kibana Change Index or Pattern ](https://github.com/tmobile/jazz-core/blob/master/wiki/images/Kibana_Index_Pattern_sc2.JPG)

2) Change the Index or Pattern

Under section "Index name or pattern" in the text box with default value "logstash-*", replace the default text with "applicationlogs". As you change the text box content, you would see submit button enabled. 

![AWS Kibana Change Index or Pattern ](https://github.com/tmobile/jazz-core/blob/master/wiki/images/Kibana_Index_Pattern_sc2.JPG)

Now click on Submit button.

![AWS Kibana on submit ](https://github.com/tmobile/jazz-core/blob/master/wiki/images/Kibana_Index_Pattern_sc3.JPG)


3) Finally click on Discovery tab on the top and you would see the logs as below:

![AWS Kibana Discover logs](https://github.com/tmobile/jazz-core/blob/master/wiki/images/Kibana_Index_Pattern_sc4.JPG)

## Issues not having "applicationlogs" setup

Some times you would be able to see 'applicationlogs' that would mean - you would need to create a API Service using Jazz Web UI and test the API Service atleast once.