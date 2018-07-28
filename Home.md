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
* Tokens - type=list, contain list of 
* CreateDt - type=string, create date in ISO format

### Secondary Local Index

### CsrfTokens

* authToken - type=string, jwt issue token
* csrfToken - type=string, short-lived csrf tokens (?? see how we can apply ttl for auto-renewal: [AWS DynamoDb TTL](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/TTL.html))