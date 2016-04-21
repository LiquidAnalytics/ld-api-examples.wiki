#Integration guide

TODO

##Publishing data from a system of record to Liquid Platform

1. Request an account with [Liquid Partner Forum](https://liquidanalytics.quandora.com/LiquidForum) so you can use it like StackOverflow to get direct answers from Liquid Platform development team. You can search the knowledge base and ask questions.
2. Become familiar with the structure of [Liquid Platform schema definitions](Item-Schema).
2. Learn to use [Mission Control](Mission-Control) to inspect and customize item schemas.
3. Study the data you are integrating and identify differences between the legacy system of record and Liquid Platform schemas. Customize either one as needed. 
4. Identify the [integration tool](Integration-tools) or an ESB that you will use to connect the legacy system of record to your Liquid Platform community.
5. Come up with a plan for the [refresh of data](Full-refresh) from the legacy system of record. You will need to be prepared to do this more than once, especially during the development stages.
6. Identify the mechanism by which the [integration tool](Integration-tools) will be connecting to the secured legacy system of record.
7. Using the [integration tool](Integration-tools) configure the mapping of legacy system data onto Liquid Platform schemas.
8. Configure the [integration tool](Integration-tools) to [push data to your community](Push-data) in response to data changes.

##Transacting against a system of record

TODO 