# Data Model

As always data model is key to storing any application. The choice of database is DynamoDB, mainly because the data entities are limited.

## Data entities

1. Tenant 
2. Queue

### Tenant
We will need to separate each tenant with a unique set of metadata and identifiers. This will help deploy the application in a multi tenant model to avoid sharing data for each tenant.


