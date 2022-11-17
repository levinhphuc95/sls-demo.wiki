## What is serverless?
Serverless computing is a cloud computing execution model in which the cloud provider runs the server, and dynamically manages the allocation of machine resources.

Pricing is based on the actual amount of resources consumed by an application, rather than on pre-purchased units of capacity.

**Pros of serverless?**
- Pay-as-you-go.
- Supported by large cloud providers (AWS, GCP, Azure).
- Managed services - no need (or very little) to worry about scaling.
- Decreased time to market.
- Language agnostic.


The building blocks of Serverless are functions.

![](https://images.viblo.asia/16c03be9-d325-4cc0-a616-b13f9dc6f55f.png)

### Faas (Function as a Service)
Function as a service (FaaS) is a serverless way to execute modular pieces of code on the edge. FaaS lets developers write and update a piece of code on the fly, which can then be executed in response to an event.

![image](https://user-images.githubusercontent.com/72752302/202346745-4afd416e-c4b3-41d9-8601-5c0e55e69188.png)

With FaaS, developers can spend more time writing application logic and less time worrying about servers and deploys. This typically means a much faster development turnaround.

## Serverless Framework
The Serverless Framework helps you develop and deploy [AWS Lambda](https://serverless.com/aws-lambda/) functions, along with the AWS infrastructure resources they require. It's a CLI that offers structure, automation and best practices out-of-the-box, allowing you to focus on building sophisticated, event-driven, serverless architectures, comprised of [Functions](https://www.serverless.com/framework/docs/providers/aws/guide/intro#functions) and [Events](https://www.serverless.com/framework/docs/providers/aws/guide/intro#events).

The Serverless Framework is different from other application frameworks because:
- It manages your code as well as your infrastructure.
- It supports multiple languages (Node.js, Python, Java, and more)

### Serverless infrastructure provider
![image](https://user-images.githubusercontent.com/72752302/202350036-20f0625d-3b51-4067-b06d-c6e7f6fff2ca.png)

### Functions

The code of a serverless application is deployed and executed in AWS Lambda functions.

Each function is an independent unit of execution and deployment, like a microservice. A function is merely code, deployed in the cloud, that is most often written to perform a single job such as:
- Saving a user to the database
- Processing a file in a database
- Performing a scheduled task

### Events

Functions are triggered by events. Events come from other AWS resources, for example:
- An HTTP request on an API Gateway URL (e.g. for a REST API)
- A new file uploaded in an S3 bucket (e.g. for an image upload)
- A CloudWatch schedule (e.g. run every 5 minutes)
- A message in an SNS topic
- A CloudWatch alert
    And more...

![image](https://user-images.githubusercontent.com/72752302/202347417-3df8b2f9-3bc2-4d0c-aed7-9e78cacbc46a.png)

When you configure an event on a Lambda function, Serverless Framework will automatically create the infrastructure needed for that event (e.g. an API Gateway endpoint) and configure your functions to listen to it.

### Resources

Resources are AWS infrastructure components which your functions use such as:
- A DynamoDB table (e.g. for saving users/posts/comments data)
- An S3 bucket (e.g. for saving images or files)
- An SNS topic (e.g. for sending messages asynchronously)
- Anything that can be defined in CloudFormation is supported by the Serverless Framework

Serverless Framework can deploy functions and their events, but also AWS resources

![image](https://user-images.githubusercontent.com/72752302/202376165-927e37ad-83c5-41d9-a4bd-5918e8c7c714.png)

### Services
A service is the Framework's unit of organization. You can think of it as a project file, though you can have multiple services for a single application.

A service is configured via a serverless.yml file where you define your functions, events and AWS resources to deploy.

![image](https://user-images.githubusercontent.com/72752302/202349426-5b84d75a-bca7-425c-8879-64687a77e396.png)

When deploying with the Framework via serverless deploy, everything in the configuration file is deployed at once.

### Plugins
You can overwrite or extend the functionality of the Framework using plugins. Every serverless.yml can contain a plugins: property, which features multiple plugins.

Serverless framework has a very rich ecosystem of plugins, view more at https://www.serverless.com/plugins
