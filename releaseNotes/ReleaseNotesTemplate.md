#Major Changes and New Features Summary

##Cloud: Awesome Feature X

TODO

##Awesome Feature Y Applies to On-premise and Cloud

TODO

#Change Log

As compared to the build currently in production, the following is a list of changes not mentioned in Major Changes section:

1. Change one
2. Change two

#Risks and Known Issues

There are no known issues or risks.

#Maintenance Window

This server deployment does not require a maintenance window.

#Special Deployment Notes

There are no special notes for this release.

#Release Schedule

| Date     | Environment|
|----------|------------|
| 9/30/2015| ProdB |
| 10/1/2015| Prod |

#ProdB Validation

Testers assigned to each customer use the current production client app to verify there are no new issues introduced in ProdB:

1. In settings change the server URL to `https://ldcloud-b.liquidanalytics.com`
2. Perform exploratory testing
3. Report only *new* issues found, distinguishing between what may be caused by the server from what is a client-side issue
	* Sync
	* Transactions
	* Registrations
	* Authentication
	* On-demand functions
	* Queries

	
#Prod Validation

Testers assigned to each customer use the current production client app to verify there are no new issues introduced in Prod:

1. In settings make sure the server URL is `https://ldcloud.liquidanalytics.com`
2. Perform exploratory testing
3. Report only *new* issues found, distinguishing between what may be caused by the server from what is a client-side issue
	* Sync
	* Transactions
	* Registrations
	* Authentication
	* On-demand functions
	* Queries

