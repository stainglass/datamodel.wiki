# Data Model

As always data model is key to storing any application. The choice of database is DynamoDB, mainly because the data entities are limited.

## Data entities


1. VisitorQueue

### Queue
For simplicity, we just have one entity that will store registered customers at the kiosk.

`{
  "id":"12354354",
  "timestamp" : "2312343322",
  "name" : "john"
}`