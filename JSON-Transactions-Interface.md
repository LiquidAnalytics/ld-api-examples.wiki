## Synchronous Transactions Against Customer Endpoints

In order for LDS to be able to send transactions to customer endpoints, 
customer needs to implement an endpoint that conforms to the following specification.

### HTTP POST

The endpoint must accept an HTTP POST protected with BASIC HTTP Authentication.

#### POST Body

HTTP body is of mime type “application/json” and is a JSON list of objects 
that conform to LD item schema. Examples of items may be obtained from Mission Control.
The list may contain only one object as of January, 2015. This may change in the future to support
multiple transactions per post.

For example, an HTTP POST submitting a Cart may look like this:

```
[
	{
	"accountId": "ACCOUNTID1",
    "cartId": "93576A49-2EA0-4FA4-8E20-KIKIKK",
    "cartType": "/Workflow/cartType[Payment]",
    "createdByUser": "oleg.dulin@liquidanalytics.com",
    "currency": "",
    "customerMessage": "This is a Test customer message",
    "description": "",
    "freightTerms": "",
    "lineItemType": "CartLineItem",
    "logisticsCode": "",
    "logo": "",
    "mediaId": "",
    "name": "93576A",
    "orderNumber": "",
    "orgPath": "/Org/company[A]/businessUnit[B]",
    "processStatus": "/Workflow/processStatus[Submit]",
    "lineItems": [
      {
        "uom": "/Data/uom[Case]",
        "itemId": "011e52927903f0af1c6a36b83861938ae0596dc9",
        "cartId": "93576A49-2EA0-4FA4-8E20-ERERGH",
        "productDescription": 
        	"Some Product Sold in Cases",
        "requestedTotalPrice": "12.0",
        "productId": "014216DCDEND1P",
        "itemType": "Product",
        "requestedQuantity": "7",
        "lineItemId": "000010"
      },
      {
        "uom": "/Data/uom[Bottle]",
        "itemId": "011e52927903f0af1c6a36b83861938ae0596dc9",
        "cartId": "93576A49-2EA0-4FA4-8E20-ERERGH",
        "productDescription": 
        	"Some Product Sold in Bottles",
        "requestedTotalPrice": "12.0",
        "productId": "014216DCDEND1P",
        "itemType": "Product",
        "requestedQuantity": "7",
        "lineItemId": "000020"
      }
    ]
	}
]
```

#### POST Response

Response format conforms to LDS Query API specification (available upon request) and is 
an array list of objects, each object carrying information about transaction results. 
For example, a response to the above Cart transaction may look like this:
```
[
	{
	    "status": "Completed",
    	"reason": "Success",
    	"message": "Cart succesfully received",
    	"tableData":		{
			"accountId": "ACCOUNTID1",
			"cartId": "93576A49-2EA0-4FA4-8E20-KIKIKK",
			"cartType": "/Workflow/cartType[Payment]",
			"createdByUser": "oleg.dulin@liquidanalytics.com",
			"currency": "",
			"customerMessage": "This is a Test customer message",
			"description": "",
			"freightTerms": "",
			"lineItemType": "CartLineItem",
			"logisticsCode": "",
			"logo": "",
			"mediaId": "",
			"name": "93576A",
			"orderNumber": "",
			"orgPath": "/Org/company[A]/businessUnit[B]",
			"processStatus": "/Workflow/processStatus[Submitted]",
			"lineItems": [
					  {
						"uom": "/Data/uom[Case]",
						"itemId": "011e52927903f0af1c6a36b83861938ae0596dc9",
						"cartId": "93576A49-2EA0-4FA4-8E20-ERERGH",
						"productDescription": 
							"Some Product Sold in Cases",
						"requestedTotalPrice": "12.0",
						"productId": "014216DCDEND1P",
						"itemType": "Product",
						"requestedQuantity": "7",
						"lineItemId": "000010"
					  },
					{
						"uom": "/Data/uom[Bottle]",
						"itemId": "011e52927903f0af1c6a36b83861938ae0596dc9",
						"cartId": "93576A49-2EA0-4FA4-8E20-ERERGH",
						"productDescription": 
							"Some Product Sold in Bottles",
						"requestedTotalPrice": "12.0",
						"productId": "014216DCDEND1P",
						"itemType": "Product",
						"requestedQuantity": "7",
						"lineItemId": "000020"
					}
				]
		}
	}	
]
```

#### Error Handling

The endpoint should always return HTTP 200 OK. A non-200 response is considered a system error.

The endpoint should indicate error conditions in the "status" and "reason" fields of the 
POST response. 

* status indicates the status of the response,
* reason indicates the reason for status,
* message is an optional message with human readable explanation for both status and reason

Status codes can be as follows:

| Status | Description |
|:---------:|:------------:|
|Completed|Transaction has been accepted by the endpoint |
|NoResult|	Transaction has resulted in an error and no result has been returned|

Reason codes can be as follows:

| Reason | Description |
|:---------:|:------------:|
|Success|Transaction has been accepted by the endpoint and processed successfully. If status==Completed and reason is not provided, reason is assumed to be Success |
|Error|	Transaction has resulted in a business logic error|
|SystemError|A system error has prevented this transaction from being processed successfully|

The endpoint should return the item that was sent in the HTTP POST with all modifications applied.
For example, in case of Carts, the customer may want to populate "orderNumber" and update 
processStatus to the next workflow state. LDS will consider transaction a failure if status=Completed
and tableData is null or empty.