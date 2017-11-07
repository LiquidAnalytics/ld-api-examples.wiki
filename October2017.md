# Major Changes and New Features Summary

1. Adding Support of SQS Queue Delay for SQS Priority Queue Actors

## Change Log

1. Setting Application Time for OpenAPI interface incase of Transaction Timeout
2. New Quote Tool method to calculate PDF Template using Confirmed Total Price Field
3. Errors during OpenAPI transaction will observe Data Mapping Schema: System Error Values Configuration
4. Adding HTTP Response Code and Response Message to OpenAPI Transaction logs

# Risks and Known Issues

No known risks or issues.

# Maintenance Window

This server deployment does not require a maintenance window.

# Special Deployment Notes

_No Special Deployment Notes_

# Release Schedule 

| Date     | Environment|
|----------|------------|
| 10/4/2017| ProdB |
| 10/5/2017| Prod |

# ProdB Validation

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

	
# Prod Validation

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