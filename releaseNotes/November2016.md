#Major Changes and New Features Summary

## Cross-region replication

This release focuses on the ability to replicate data between Liquid Platform multicommunity environments. This capability is now fully production ready.

#Change Log

1. Ability to specify path override on Entitlement Queries. This improves flexibility when customizing entitlements.
2. Replication of items, item history, transactions, and configuration is now individually configurable and production ready.
3. Improvements to memory utilization and stability of the server.


#Risks and Known Issues

No known risks or issues.

#Maintenance Window

This server deployment does not require a maintenance window.

#Special Deployment Notes

This release requires that the WebSocket relay is updated as well.

#Release Schedule 

| Date     | Environment|
|----------|------------|
| 11/2/2016| ProdB |
| 11/3/2016| Prod |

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