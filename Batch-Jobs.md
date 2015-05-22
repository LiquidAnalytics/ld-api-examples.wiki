## Import

Use this API to import JSON or CVS files to Liquid Decisions

POST /ls/api/batch/import

Post Parameters:

OAuth2 Access Token

|Parameter| Description|
|:-------:|:----------:|
|jobName|The name for the import job|
|itemType| Item type as per LD schema that the job will be importing|
|file| The file that contains the items to be imported|
|contentType| The file data type {'application/json','plain/text'}|
|notificationEmail|Optional: An email address that will be updated with the jobs' status|

Example: 

```python

files = {'file': ('data.json', open('data.json', 'rb'), 'application/json', {'Expires': '0'})}

parameters = {
              'notificationEmail': 'david.rivera@liquidanalytics.com', 
              'jobName': 'Python Job',
              'contentType':'application/json',
              'itemType':'Attendee'}

responce = requests.post(
                     server + '/ls/api/batch/import'.format(com), 
                     headers={'Authorization':'Bearer ' + accessToken}, 
                     files=files, 
                     data=parameters)

```
