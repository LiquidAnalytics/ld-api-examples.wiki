### Major Changes and New Features Summary. All changes are cloud only.

## Optimization of Predictive Entitlements Ticket #845
Predictive Entitlements process ensures that item types being permission have a task count higher than 0 before permissioning the item type.

## Loading Server Cryptographic keys from local directory
This improvement allows the server to continue to authenticate existing user tokens and grant new tokens in the case of an S3 outage.

## OpenAPI support for swagger.json

## OpenAPI open bundle support with Community Specific URL

## Removed Support for ActiveMQ and JMS
Refactored deprecated configuration and code for unused ActiveMQ and JMS queue managing architectures.

## Asynchronously updating Task/LESState Items

## Temporary Storing OData requests
The LDS Server will store external OData Interface request for 7 days.

## Fixing Last Transaction Field in Device Information
Last Transaction Field was previously being incorrectly set to Device Information Version.

## Adding retry logic to REST Service calls
REST Service calls can now be configured to retry incase of connection timeout.

## Transaction Processor Polling Optimizations
Device Transaction Poll has been updated to evenly divide its connection timeout allotment  between all Transactions to ensure that they are all processed without causing a Connection Timeout on the Device. 

After a Transaction has been completed in order to account for the potential race condition of an item being updated immediately after, the Item processing time is now compared to the Transaction processing time to determine if the Item latest revision reflects any updates due to the Transaction. 