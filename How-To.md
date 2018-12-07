* [How do I attach my custom Lambda function to authenticate my API Gateway requests?](https://github.com/tmobile/jazz/wiki/How-To#how-do-i-attach-my-custom-lambda-function-to-authenticate-my-api-gateway-requests)
* [How do I stream my logs to Splunk?](https://github.com/tmobile/jazz/wiki/How-To#how-do-i-stream-my-logs-to-splunk)

# How do I attach my custom Lambda function to authenticate my API Gateway requests?

* You can leverage AWS API Gateway's Custom Authorizer [feature](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-use-lambda-authorizer.html) to enable Authentication and Authorization for your API resource. This can easily be done for APIs created using Jazz by updating your API's swagger. 
* Lets see this through an example:
    * Using Jazz, create a Lambda function that will handle authentication. In this example, let's say we gave namespace as **myNamespace** and service name as **myAuthorizer** while choosing service type of _function_.
    * Now lets start updating the swagger (swagger/swagger.json) of your service (API). 
    * Add a security definition node at the root (similar to [here](https://github.com/tmobile/jazz/blob/master/core/jazz_services/swagger/swagger.json#L1243))
        ```
        "securityDefinitions": {
            "{envPrefix}-myNamespace-myAuthorizer": {
            "type": "apiKey",
            "name": "Authorization",
            "in": "header",
            "x-amazon-apigateway-authtype": "custom",
            "x-amazon-apigateway-authorizer": {
                "authorizerCredentials": "{conf-role}",
                "authorizerResultTtlInSeconds": 300,
                "authorizerUri": "arn:aws:apigateway:{conf-region}:lambda:path/2015-03-31/functions/arn:aws:lambda:{conf-region}:{conf-accId}:function:{envPrefix}-myNamespace-myAuthorizer-{envmnt}/invocations",
                "type": "token"
            }
            }
        }
        ```
    * For each API resource, that you want to protect, you will add a _security_ section (similar to [here](https://github.com/tmobile/jazz/blob/master/core/jazz_services/swagger/swagger.json#L250)). If you are enabling CORS, you don't want to add protection to your OPTIONS request.
        ```
        "security": [
            {
                "{envPrefix}-myNamespace-myAuthorizer": []
            }
        ]
        ```

# How do I stream my logs to Splunk?
