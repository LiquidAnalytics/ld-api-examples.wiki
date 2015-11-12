## Scenario

A resource server needs to validate Liquid Platform OAuth 2.0 token in response to an action from the app.

## Flow

1. The app makes an HTTP request to the resource server with `Authorization` header as [described in the RFC](https://tools.ietf.org/html/rfc6750#page-5). The header looks like this:

|------|-----|
|Header|Value|
|------|-----|