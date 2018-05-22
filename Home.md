# Getting Started Mail Merger application

This document describes about the below

* Overview
* High level architecture and design
* Information Model
* REST API end points 
* Use case workflows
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

## High level architecture and design
<Image1>

Mail-Merger application is designed using AWS serverless architecture framework. 

1. API regional end point to access S3 static content:

	HTML, CSS, JavaScript and all static content will be stored in Amazon S3 bucket and AWS API end point for the static website is exposed over s3 bucket having the integration type configured as AWS service. 
	Since API end points are public, API regional end points are configured for the API authorization.

2. API regional end points to access serverless backend:

	Lambda function is deployed with spring lambda container handler to do the spring MVC routing to access the rest apis. SWAGGER configurations are enabled to access the SWAGGER 
	api-docs and SWAGGER UI to access the rest apis. API end points are configured over the lambda function via AWS Proxy integration, all web requests coming from the Website will be invoking the backend API end points.
	Backedn API end points are mainly email templates api and email processor api. Templates api uses the AWS resources of S3 bucket to store the email templates and dynamo DB to store the metadata of templates.
	and email processor api uses dynamo db to store the metadata of the email logs and send the email to the users provided in the distribution list.
	S3 version is enabled to support the update operations. KMS-SSE is used to enable serverside encryption in S3 bucket and DynamoDB

3. API Authorization:

	Trust Builder/PING can be used as authorizers to do the TAM authentication and authorization. In higher environments(QA,PSE and PROD), DTCC participants and users can access the website url via DTCC portal.
	DTCC portal redirects the browser request to the Datapower to do the TAM authentication	and authorization via CRS and TrustBuilder. Since TrustBuilder or PING(up coming) needs more DTCC infrastructure configurations, 
	we have used IPAuthorizer to prevent the public traffic from internet. IP Authorizer is a lambda function created to white list the DTCC traffic and deny the external traffic coming from internet.
	
4. Security: 
   
	IAM roles are used to get the invoke permissions from API to lambda function and Lambda to access S3 buckets and Lambda to access dynamodb
	SSE-KMS is used as server side encryption for S3 buckets and dynamo database
	STS assume role is used to spin up the AWS infrastructure using terraform templates
	AWS certificate manager is required to do the Route53 configuration over API custom domain end point.
	
5. Monitoring:

	API end point should be enabled for Access logging and Cloudwatch logs for the debug and audit process.
		
		
6. Route 53 needs to be configured for the client facing domain name.
		
   
7. Resilience:

   Route 53 active active set up based on latency:

	  Deploy the regional end point API Gateway and Lambda in two regions us-east-1 and us-west-2.
	  Create a custom domain name and choose the regional API endpoint type and configure custom domain name as mail.merger.gtr.dtcc.com in both regions
	  Use the host name of the custom domain names from each region, for example, xxxxxx.execute-api.us-east-1.amazonaws.com and xxxxxx.execute-api.us-west-2.amazonaws.com,
	  to configure record sets in Route 53 for the client facing domain name  mail.merger.gtr.dtcc.com
  
	  A Route 53 health check must be configured on regional endpoint(us-east-1) to check the health of the services. 
	  In higher environments, health check regional end point should do a deep ping to check all services, a lambda function can check all the dependencies like other api services, 
	  databases and external services
	  
	  Two S3 buckets for Static content and templates are setup for the cross region replication having buckets version enabled. Data will be replicated from from us-east-1 to us-west-2 having
	  a latency.
	  
	  Two dynamodb tables for Email logs and templates are created in us-east-1 and corresponding global tables are created in the us-west-2 region to set up the  cross regions replication.
	  Data gets replicated between the regions using dynamo db streams over KPL-KCL architecture
	  







This document describes about the high level design architecture, process flow, various components involved, and the entity relationships.

# Entity Relationship Diagram

There are mainly 3 entities involved.
* Email
* Template
* Log

## Email 
Email entity describes the following properties of the Email

* from - this is the unique keyfor the email entity, which identifies the from user the email came from
* distributionList - distribution list to which the email needs to be sent
* templateName - template name associated with the email
* replacementParams - comma separated key value pairs, that will be replaced in template (user:Vijay,today:5/16/2018)
* subject - Subject of the email
* body - body of the email ( This is the template message after replacing the values in the template)

## Template
This entity describes the properties of the entity

* name - This is the unique key for template entity, which identifies the template name
* id - auto generated template id
* type - Template type ( current code supports html and plain)
* body - template message
* replacementParams - comma separated key value pairs that will be accepted by this template.(Ex: user:User-Name, today:Today-Date)
* creationDateTime - template creation date time
* updatedDateTime - template updated date time

## Log
This entity describes the properties that will logged, during the mail merge process
* userId
* templateName - Template name that the user selected to associate with the email
* from - from which the email came from
* id - autogenerated
* distributionList - distribution list of an email
* replacementParams - replacement parameters from the email or template ???
* creationDateTime - creation date time of this log 
* 








