# Getting Started Mail Merger application

This document describes about the below

* Overview
* 
* Information Model
* REST API end points and Use case diagram
* High level architecture and design
* Swagger API contract for Admin and Application users
* Tech stack details
* Pre-requisites
* Provision environment and deployment instructions (CI-CD tools)  
* Automation details
* How to scale up for production
* Security, resilience
* how to run
* sample example

## Overview

Mail merger application is designed to send emails to users of the external application.
Key use cases include sending an email to an individual user and broadcasting an email to multiple users at once. HTML template files are used to represent the email's boilerplate text and graphics. Within the boilerplate are placeholder markers for content provided by the application as a list of "name-value" pairs. The name of each pair identifies a marker location within the boilerplate to be replaced; the value of each pair contains the text to be inserted into that location.

## Information Model
image...

This diagram shows the main entities involved and their replationship

### Email

The below properties define the email entity

*indicates the mandatory and O represents optional 

1. requestId* - This is the primary key and identifies unique application request to send email
2. templateName* - template name associated with the email
3. distributionList* - distribution list to which the email needs to be sent
4. replacementParams* - comma separated key value pairs, that will be replaced in templat3 (user:Team3,today:5/16/2018)
5. priority* - sets email priority , an integer between 1 to 10 , 1 as the highest and 10 as the lowest priority 
6. subject(O) - Subject of the email, this is optional 


### Template
The below properties define Template entity. It represents the boilerplate content of the email and contains the placeholder markers that needs to be replaced by the user.

1. name* - This is the primary key which identifies the template name
2. id - auto generated template id
3. type* - Template type (current code supports HTML)
4. body* - template message in base64 encoded form (Note: zip file will be transformed to base64 encoded text)
5. replacementParams* - comma separated key value pairs that will be accepted by this template.(Ex: **user:**User-Name, **today:**Today-Date)
6. createdBy - username of who created this template
7. creationDateTime - template creation date time
8. updatedDateTime - template updated date time

### Log
This entity describes the properties that will logged, during the email send process
1. id - auto generated, 
2. appId* - unique Id of the external application
3. appRequestId* - unique email request Id of the external application
4. templateName* - Template name that the user selected to associate with the email
5. distributionList* - distribution list of the email sent
6. replacementParams* - replacement parameters from the external application
7. creationDateTime - creation date time of this log 

Below API end points can be derived when we traverse through above information model.

GET /mail-merger/email/templates
GET /mail-merger/email/templates/{name}
POST /mail-merger/email/templates
PUT /mail-merger/email/templates/{name}
DELETE /mail-merger/email/templates/{name}

GET /mail-merger/email/logs
POST /mail-merger/email/send ( Note: here send as control resource)

## REST API end points and Use case diagram
image...

The above diagram shows the REST end points that can be accessed by the administrator and external application.

* Administrator
1. Create Templates: POST /mail-merger/email/templates
2. Update Template:  PUT /mail-merger/email/templates/{name}
3. Delete Template: DELETE /mail-merger/email/templates/{name}
4. Find all templates: GET /mail-merger/email/templates
5. Find by template name: GET /mail-merger/email/templates/{name}
6. Find all logs: GET /mail-merger/email/logs

* Application
1. Find all templates: GET /mail-merger/email/templates
2. Find by template name: GET /mail-merger/email/templates/{name}
3. Send Email: POST /mail-merger/email/send

## Technical details
* Tech Stack
   1. AWS S3, Lambda, Dynamo DB, IAM, KMS, Cloud watch
   2. Swagger api docs for the REST API documentation and Swagger UI to access the API contract
   3. Terraforms templates to spin up the environment
   4. CloudBees, JobDSL and groovy 
   5. Spring serverless lambda container
   6. Spring dynamo db repositories
   7. Springboot email
   8. Angular JS with AD components to develop Web UI

* High level architecture and design
image..

Mail-Merger application is designed using AWS serverless architecture framework. 

1. API regional end point to access S3 static content:

	HTML, CSS, JavaScript and all static content will be stored in Amazon S3 bucket and AWS API end point for the static website is exposed over s3 bucket having the integration type configured as AWS service. 
	Since API end points are public, API regional end points are configured for the API authorization.

2. API regional end points to access serverless backend:

	Lambda function is deployed with spring lambda container handler to do the spring MVC routing to access the rest api's. API end points are configured over the lambda function via AWS Proxy integration, all web requests coming from the Website will be invoking the backend API end points.
	Backend API end points are Templates API and Email Send API. 
 Templates API uses AWS S3 bucket to store the email templates and dynamo DB to store the metadata of templates.
 Email Send API uses dynamo db to store the metadata of the email logs and sends email to the users.
	S3 version is enabled to support the update operations. KMS-SSE is used to enable serverside encryption in S3 bucket and DynamoDB
        **NOTE:** Springboot is used to load the swagger configurations and access the SWAGGER api-docs and SWAGGER UI  in the local environment setup. 

3. API Authorization:
	Trust Builder/PING are DTCC custom authorizers to do the TAM authentication and authorization. In higher environments(QA,PSE and PROD), DTCC participants and users can access the website url via DTCC portal.
	DTCC portal redirects the browser request to the Datapower to do the TAM authentication	and authorization via CRS and TrustBuilder. Since TrustBuilder or PING(up coming) needs more DTCC infrastructure configurations, 
	and  IPAuthorizer can be used to prevent the public traffic from the internet.
IP Authorizer is a lambda function created to white list the DTCC traffic and deny the external traffic coming from the internet.
	
4. Security: 
   
	IAM roles and policies are set up to get the invoke permissions from API to lambda function
        IAM roles and policies are set up to get the invoke permissions from lambda to S3 bucket
        IAM roles and policies are set up to get the invoke permissions from lambda to dynamodb
	SSE-KMS is used as server side encryption for S3 buckets and dynamo database
	STS assume role is used to spin up the AWS infrastructure using terraform templates
	AWS certificate manager is required to do the Route53 configuration over API custom domain end point.
	
5. Monitoring:
	API end points should be enabled for Access logging and Cloudwatch logs for the debug and audit process.

6. Route 53 needs to be set up for the client facing domain name.
 
7. Resilience:

   Route 53 active active set up based on latency:

	  Deploy the regional end point API Gateway and Lambda in two regions us-east-1 and us-west-2.
	  Create a custom domain name and choose the regional API endpoint type and configure custom domain name as mail.merger.gtr.dtcc.com in both regions
	  Use the host name of the custom domain names from each region, for example, xxxxxx.execute-api.us-east-1.amazonaws.com and xxxxxx.execute-api.us-west-2.amazonaws.com,
	  to configure record sets in Route 53 for the client facing domain name  mail.merger.gtr.dtcc.com
  
	  A Route 53 health check must be configured on regional endpoint(us-east-1) to check the health of the services. 
	  In higher environments, health check regional end point should do a deep ping to check all services, a lambda function can check all the dependencies like other api services, 
	  databases and external services
	  
	  Two S3 buckets for Static content and templates are setup for the cross region replication having bucket version enabled. Data will be replicated from from us-east-1 to us-west-2 having
	  a latency.
	  
	  Two dynamodb tables for Email logs and templates are created in us-east-1 and corresponding global tables are created in the us-west-2 region to set up the  cross regions replication.
	  Data gets replicated between the regions using dynamo db streams over KPL-KCL architecture
	  

 
## Swagger API contract for Admin and External Application

* Admin API contract specification
  image..link
Administrator can access the below end points by loading the swagger template from https://editor.swagger.io/

1. Create Templates: POST /mail-merger/email/templates
   Refer json request sample: mail-merger/request/create_template.json
  
**NOTE:** zip file is encoded as base64 encoded byte string and this is the body attribute value provided in the json.

2. Update Template:  PUT /mail-merger/email/templates/{name}
   Refer json request sample: mail-merger/request/update_template.json
**NOTE:** zip file is encoded as base64 encoded byte string and this is the body attribute value provided in the json.

3. Delete Template: DELETE /mail-merger/email/templates/{name}
   Refer json request sample: mail-merger/request/delete_template.json

4. Find all templates: GET /mail-merger/email/templates
   Invoke the above API with out passing parameters
   
5. Find by template name: GET /mail-merger/email/templates/{name}
   Invoke the above API by passing the template name as parameter
   Ex: /mail-merger/email/templates/HtmlTemplate1

6. Find all logs: GET /mail-merger/email/logs
   Invoke the above API with out passing parameters



* External Application API contract specification
External Application can access the below end points by loading the swagger template from https://editor.swagger.io/

1. Find all templates: GET /mail-merger/email/templates
   Invoke the above API with out passing parameters
   
2. Find by template name: GET /mail-merger/email/templates/{name}
   Invoke the above API by passing the template name as parameter
   Ex: /mail-merger/email/templates/HtmlTemplate1

3. Send Email: POST /mail-merger/email/send
   Refer json request sample: mail-merger/request/send_email.json













