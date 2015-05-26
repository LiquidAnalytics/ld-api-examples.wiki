## Import

Use this API to import JSON or CVS files to Liquid Decisions

POST /ls/api/batch/import

### Post Parameters:

OAuth2 Access Token

|Parameter| Description|
|:-------:|:----------:|
|jobName|The name for the import job|
|itemType| Item type as per LD schema that the job will be importing|
|file| The file that contains the items to be imported|
|contentType| The file data type {'application/json','plain/text'}|
|notificationEmail|Optional: An email address that will be updated with the jobs' status|

### Example: 

```python

files = {'file': ('data.json', open('data.json', 'rb'), 'application/json', {'Expires': '0'})}

parameters = {
              'notificationEmail': 'example@email.com', 
              'jobName': 'Attendee Import Job',
              'contentType':'application/json',
              'itemType':'Attendee'}

responce = requests.post(
                     server + '/ls/api/batch/import'.format(com), 
                     headers={'Authorization':'Bearer ' + accessToken}, 
                     files=files, 
                     data=parameters)

```

### Job Import Request Response

After the file that contains the data to be imported is completely uploaded to the LDS server a job status response will be returned with information about the job and its job Id that can be used to further query the job's status. The response will be in json format and contain the following fields:

|Parameter| Description|
|:-------:|:----------:|
|submitTime|The time the job was submitted|
|jobId|A unique job identifier that can be used to query job status|
|notificationEmail|Optional: An email address that will be updated with the jobs' status|
|jobName|The name for the import job|
|contentType| The file data type {'application/json','plain/text'}|
|itemType| Item type as per LD schema that the job will be importing|
|recordsProcessed| The total counts of records from the job that have been processed|
|runTime|The actual runtime of the server in milliseconds|
|status| The current job status|
|reason| A message that details the current job status|

### Example:
```json
{
  "submitTime": "2015-05-26T13:35:25+0000",
  "jobId": "e25a5d4b-f9a5-4794-9ac2-4e026c0df40d",
  "notificationEmail": "example@email.com",
  "jobName": "Attendee Import Job",
  "contentType": "application/json",
  "itemType": "Attendee",
  "recordsProcessed": "0",
  "runTime": "0",
  "status": "Accepted",
  "reason": "The file has been stored and the job is ready for processing"
}
``` 