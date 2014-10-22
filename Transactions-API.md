## POST /ls/api/transactions/submit

POST parameters are analogous to the [[Upsert API]]. 

The response is a list of transaction delivery confirmation objects, confirming that transactions were indeed received by the LDS. Each transaction delivery confirmation has the following fields:

```json
{
        "timestamp" :  long value in ms, indicates when the transaction was received by LDS,
        "clientId" : clientId of the item,
        "transactionId": transactionId assigned by LDS,
        "accepted" : boolean true/false indicating whether the transaction has been accepted for processing,
        "deliveryReason" : reason for the value in the accepted field, can be DuplicateRevision, NoRevision, QueueFailure, ItemAlreadyExists, PrimaryFieldsModified, NoSchema, NoId, UnsupportedOperation, Rejected, TransactionInProgressForItem
        "action" : indicates the action on the item
}
```

The caller can then use this confirmation to "poll" for the status of the transaction.

POST /ls/api/transactions/poll

POST parameters include the authorization header, and the body of the post is a list of transaction delivery confirmations received as a result of submit.

Response is a list of items, if any are available, that are result of the executing this transaction.
POST /ls/api/transactions/handleReceipt

Used by LES to send transaction receipt back to LDS. More info to come shortly.
Complete Example

See [rapidCart.js](https://github.com/LiquidAnalytics/ld-api-examples/blob/master/nodejs/testharness/src/rapidCart.js) for an example on how to submit and poll for a transaction.