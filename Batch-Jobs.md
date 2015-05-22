## Import

Use this API to import JSON or CVS files to Liquid Decisions

POST /ls/api/batch/import

Post Parameters:

|Parameter| Description|
|:-------:|:----------:|
|jobName|The name for the import job|
|itemType| Item type as per LD schema that the job will be importing|
|file| The file that contains the items to be imported|
|contentType| The file data type {'application/json','plain/text'}|
|notificationEmail|Optional: An email address that will be updated with the jobs status|