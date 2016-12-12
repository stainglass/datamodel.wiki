## Choice of Database

As always data model is key to storing any application. The choice of database is MongoDB, mainly because the data entities are limited and performance requirement is high.

This option is a shared or dedicated MongoDB cluster. Single None cluster will also work but not recommend for production as this can lead to data loss if the node fails. 

Read more about option at

[MongoDB](https://www.mongodb.com)

## Data Collections
For simplicity, we just have one collection that will store registered customers at the kiosk.


1. VisitorQueue



`{
  "id":"12354354",
  "timestamp" : "2312343322",
  "name" : "john"
}`





