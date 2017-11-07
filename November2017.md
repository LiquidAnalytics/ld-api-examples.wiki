# Major Changes and New Features Summary

1. Refactoring Liquid Token Validation flow to lower backend database impact per API call

## Change Log

1. Adding community name to scheduled service task Triggers to avoid Triggers with same names getting overridden
2. Setting community header for UserStatus System Item in the case it does not exist for an existing User
3. Adding error response to SetProperties API in the case Device Information cannot be found

# Risks and Known Issues

No known risks or issues.

# Maintenance Window

This server deployment does not require a maintenance window.

# Special Deployment Notes

_No Special Deployment Notes_

# Release Schedule 

| Date     | Environment|
|----------|------------|
| 10/8/2017| ProdB |
| 10/9/2017| Prod |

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