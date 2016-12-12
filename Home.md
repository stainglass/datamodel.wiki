# Data Model

As always data model is key to storing any application. The choice of database can be DynamoDB or MongoDB, mainly because the data entities are limited and performance requirement is high.

## Data Collections


1. VisitorQueue

### Queue
For simplicity, we just have one entity that will store registered customers at the kiosk.

`{
  "id":"12354354",
  "timestamp" : "2312343322",
  "name" : "john"
}`


## Database with MongoDB

This option is a shared or dedicated MongoDB cluster. Single None cluster will also work but not recommend for production as this can lead to data loss if the node fails. 

Read more about option at

[MongoDB](https://www.mongodb.com)

