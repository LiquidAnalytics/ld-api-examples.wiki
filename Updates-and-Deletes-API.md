## Updates

Use this API to get a list of records that have been modified since last time the API was called.

POST /ls/api/items/updates

Post parameters:

| Parameter | Description |
|:---------:|:------------:|
|itemType|Item type as per LD schema |
|processedAfter|	Timestamp . 0 to retrieve all data from the beginning.|
| lastId|   	 Item h_id. Null (not specified) to retrieve all data from the beginning.|
|max 	|Maximum number of results to return |

The output of the API has the following structure:

```json
{
	“items”: [ 
    //Items in LD Item JSON structure 	
    ],
	“maxProcessedAt”: maximumTimestampOfReturnedItems,
    "lastId": lastItemIdOfReturnedITems
}
```

The API should be called repeatedly until items.length()<max to retrive all items updated since specific time. The next call should be made with the value from last maxProcessedAt and lastId, rather than caller’s clock to ensure accuracy. 

For example, initial call to retrieve all "Account" items:

```python
headers = {'content-type':'application/json', 'Authorization':'Bearer ' + accessToken}
resp = requests.post(options.hostUrl + '/ls/api/items/updates', headers=headers, data={
       "itemType":"Account",
       "max":10,
       "processedAfter":0}
      )
```

The result will look like this:
```json
{
    "items" : [
 
    ]
}
```

For example, the following Python script illustrates how to retrieve all updates Sources since March 1st in batches of 10: https://github.com/LiquidAnalytics/ld-api-examples/blob/master/python/updates.py