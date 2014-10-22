Valid OAuth2 access token is required to perform REST API operations.

## OAuth2 Flow Explained

Liquid Decisions conforms to the [ IETF RFC-6749](http://tools.ietf.org/html/rfc6749) . Please refer to the RFC for the protocol details.

## Using Scope

Scope is a space-delimited set of k=v properties that tell LD server the scope of authentication. The valid parameters are:

| Param |	Explanation |
|:-----:|:-----------------:|
|deviceId|Device ID|
|community|Community|

deviceId is optional and is only required for off-line sync enabled apps, like Liquid Decisions. 
community should be specified if it is known in advance. If it is not /ls/api/oauth2/setCommunity API must be invoked once selected.

An example scope value may be:

scope=MyCommunity

