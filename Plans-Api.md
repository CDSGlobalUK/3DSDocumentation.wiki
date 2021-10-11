# Getting the Available Plans

You are able to call the WebApi to retrieve what plans have been assigned to your account, this allows you to bring the plans, their details and their Ids into your back office system, so that you can display them to your users.

## Authentication

The WebApi has to be Authenticated by Bearer Token, all communications to the API require a bearer token to be sent in.

> NOTE : the token will expire after 20 minutes, so if your customer or journey takes longer than this, you will need to get a new bearer token and re-configure the widget.

> Note : That there will be different credentials for each environment that you use.
### Environment

|Environment|Endpoint|
|--- |--- |
|Testing|https://appstesting.cdsglobal.co.uk/infinity/webapi/api/authentication/GetToken|
|Staging|https://appstaging.cdsglobal.co.uk/infinity/webapi/api/authentication/GetToken|
|Production|https://apps.cdsglobal.co.uk/infinity/webapi/api/authentication/GetToken|



### Swagger Docs

Find below links to swagger documentation, which will have more detail on the schemas and Api Calls, for this particular example you would need to expand the Plans section.

|Environment|Swagger Url|
|--- |--- |
|Testing|https://appstesting.cdsglobal.co.uk/infinity/webapi/swagger|
|Staging|https://appstaging.cdsglobal.co.uk/infinity/webapi/swagger|
|Production|https://apps.cdsglobal.co.uk/infinity/webapi/swagger|

### Getting The Bearer Token
In the first instance you will need to call the authentication/GetToken Method using basic Authentication.

As you can see from the below example this API requires Basic Authentication, these details are your username and password as supplied by CDS Global for the relevant environment

```HTTP
GET /infinity/webapi/api/Authentication/GetToken HTTP/1.1
Host: https://appstesting.cdsglobal.co.uk
PublisherCode: PUBC
Authorization: Basic XXXXXXXXXXXXXXXX
```

```Javascript
var settings = {
  "url": "https://appstesting.cdsglobal.co.uk/infinity/webapi/api/authentication/GetToken",
  "method": "GET",
  "timeout": 0,
  "headers": {
    "PublisherCode": "PUBC",
    "Authorization": "Basic XXXXXXXXXXXXXXXX"
  },
};

$.ajax(settings).done(function (response) {
  console.log(response);
});
```

### Get the Plans
Now that you have the Bearer Token you are able to call the plans API using a HTTP GET

> Note that the Api accepts a parameter of showExpired, this is optional and will default to false, if you supply a true in this parameter you will receive back all plans even if those plans have expired on the CDS Globals systems.

#### HTTP
```HTTP
GET /infinity/webapi/api/plans/Plans?showExpired=false HTTP/1.1
Host: https://appstesting.cdsglobal.co.uk
PublisherCode: PUBC
Authorization: Bearer XXXXXXXXXXXXXXXX
```
#### Javascript (JQuery)
```Javascript
var settings = {
  "url": "https://appstesting.cdsglobal.co.uk/infinity/webapi/api/plans/plans?showExpired=false",
  "method": "GET",
  "timeout": 0,
  "headers": {
    "PublisherCode": "PUBC",
    "Authorization": "Bearer XXXXXXXXXXXXXXXX"
  },
};

$.ajax(settings).done(function (response) {
  console.log(response);
});
```
### Response

[Payment Methods Enum](https://github.com/CDSGlobalUK/3DSDocumentation/wiki/PaymentMethods)

```json
[
    {
        "id": 114,
        "promotionCode": "TESTPROMO",
        "publisherId": 0,
        "choiceCode": "4300CC",
        "itemCode": "EMP",
        "price": 43.00,
        "currency": "GBP",
        "countryCode": "GBR",
        "zoneCode": "UK",
        "isProduct": false,
        "numberOfIssues": 13,
        "paymentMethods": "CCCT",
        "description": "MAG CC for £43"
    }
]
```