## Change Log

### Fixing Last Transaction Field in Device Information
Last Transaction Field was previously being incorrectly set to Device Information Version.

### Adding retry logic to REST Service calls
REST Service calls can now be configured to retry incase of connection timeout.

### Transaction Processor Polling Optimizations
Device Transaction Poll has been updated to evenly divide its connection timeout allotment  between all Transactions to ensure that they are all processed without causing a Connection Timeout on the Device. 

After a Transaction has been completed in order to account for the potential race condition of an item being updated immediately after, the Item processing time is now compared to the Transaction processing time to determine if the Item latest revision reflects any updates due to the Transaction. 