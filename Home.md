# AwsLambdaSampleAuthApp

Simple application that serves the html content via a lambda uses a custom authorizer to authenticate requests.

## Schema

Dynamodb is used for datastore for this sample. It has the following schema.

### Users

* UserId - type=string, sha-1 string
* Username - type=string
* Firstname - type=string
* Lastname - type=string
* Active - type=boolean
* Tokens - type=list, contain list of objects with following keys:
  * tokenValue - type=string, jwt issued token
  * created - type=string, create date in ISO format
  * expire - type=string, expiration date of the token in ISO format
* CreateDt - type=string, create date in ISO format
