## Synchronous Transactions Against Customer Endpoints

In order for LDS to be able to send transactions to customer endpoints, 
customer needs to implement an endpoint that conforms to the following specification.

### HTTP POST

The endpoint must accept an HTTP POST protected with BASIC HTTP Authentication.

#### POST Body

HTTP body is of mime type “application/json” and is a JSON list of objects 
that conform to LD item schema. The list may contain one or more objects. 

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
        "productDescription": "Some Product Sold in Cases",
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
        "productDescription": "Some Product Sold in Bottles",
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
						"productDescription": "Some Product Sold in Cases",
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
						"productDescription": "Some Product Sold in Bottles",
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


