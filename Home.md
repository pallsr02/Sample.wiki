This document describes about the high level design architecture, process flow, various components involved, and the entity relationships.

# Entity Relationship Diagram

There are mainly 3 entities involved.
* Email
* Template
* Log

## Email 
This contains the following fields

* from - this is unique key, which identifies the use the email came from
* distributionList - distribution list to which the email needs to be sent
* templateName - template name associated with the email
* replacementParams - replacement values that needs to be substituted in the template
* subject - Subject of the email
* body - body of the email ( This is the template message after replacing the values in the template)







