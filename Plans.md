# Plans

## Summary

The CDS Global widget also supports a more streamlined version of initiaslising the payment widget.

This method allows you as a developer to only supply the customers billing address, shipping address and a "plan Id".

The plan Id corresponds to a set of data that we at CDS manage and explodes all of the relevant information out into the widget so that you do not have to manage it.

Items, such as promotion code, price and currency are all held behind the plan id.

Plans that you have access too can also be queried through our WebApi so that you can manage the and sync the details to your own platform

## Configuration

There are two ways to construct the payload that needs to be sent to the widget, one being part of the javascript library, the other by using CDS Globals SDK, below you will find before methods of payload construction
[SDK](#SDK)

- Method 1: [Javascript](#Payload-Construction-Javascript)
- Method 2: [SDK](#SDK)
  

### Payload Construction (Javascript)

#### Customer Schema

This schema can be used for both the Billing and Shipping addresses


```JSON
    "WebCustomer": {
        "type": "object",
        "properties": {
          "title": {
            "type": "string",
            "nullable": true
          },
          "surname": {
            "type": "string",
            "nullable": true
          },
          "referenceNumber": {
            "type": "string",
            "nullable": true
          },
          "otherNames": {
            "type": "string",
            "nullable": true
          },
          "forename": {
            "type": "string",
            "nullable": true
          },
          "dateOfBirth": {
            "type": "string",
            "format": "date-time"
          },
          "customerAddress": {
                "Address": {
                    "type": "object",
                    "properties": {
                    "address1": {
                        "type": "string",
                        "nullable": true
                    },
                    "address2": {
                        "type": "string",
                        "nullable": true
                    },
                    "address3": {
                        "type": "string",
                        "nullable": true
                    },
                    "addressCode": {
                        "type": "string",
                        "nullable": true
                    },
                    "communicationPreference": {
                        "type": "string",
                        "nullable": true
                    },
                    "companyName": {
                        "type": "string",
                        "default": "",
                        "nullable": true
                    },
                    "contactDetails": {
                        "type": "array",
                        "items": {
                             "ContactDetail": {
                                "type": "object",
                                "properties": {
                                    "contactChannel": {
                                        "type": "string",
                                        "nullable": true
                                    },
                                    "contactValue": {
                                        "type": "string",
                                        "nullable": true
                                    }
                                }
                            },  
                        },
                        "nullable": true
                    },
                    "country": {
                        "type": "string",
                        "nullable": true
                    },
                    "countryCode": {
                        "type": "string",
                        "nullable": true
                    },
                    "county": {
                        "type": "string",
                        "nullable": true
                    },
                    "department": {
                        "type": "string",
                        "nullable": true
                    },
                    "jobTitle": {
                        "type": "string",
                        "nullable": true
                    },
                    "organisation": {
                        "type": "string",
                        "nullable": true
                    },
                    "postCode": {
                        "type": "string",
                        "nullable": true
                    },
                    "psCode": {
                        "type": "string",
                        "nullable": true
                    },
                    "town": {
                        "type": "string",
                        "nullable": true
                    },
                    "stateCode": {
                        "type": "string",
                        "nullable": true
                    }
                }
            },
          },
        }
      },
```

#### Example Payload

- planId: This is the plan that is assiocated with the price, currency and offers, you are able to see the available plans to you be using this [WebApi](https://github.com/CDSGlobalUK/3DSDocumentation/wiki/plans-api).
- Order: The main payload, this is where you put your billing and shipping objects
- Quantity: The number of items to be ordered
- PublisherCode: This is the publisher you are working with, the codes will be supplied by CDS Global

```javascript
var datatoLoad = JSON.stringify({
    planId: 9,
    Order: {
        quantity: 1,
        "publisherCode" : "TABL",
        "billingCustomer": {
            "title": "Mr",
            "surname": "Smith",
            "referenceNumber": null,
            "otherNames": null,
            "forename": "FirstName",
            "dateOfBirth": "0001-01-01T00:00:00",
            "customerAddress": {
                "psCode": null,
                "postCode": "nw5 3dh",
                "organisation": null,
                "jobTitle": null,
                "department": null,
                "county": "",
                "countryCode": "GBR",
                "town": "london",
                "country": "United Kingdom",
                "companyName": null,
                "communicationPreference": null,
                "addressCode": "01",
                "address3": "",
                "address2": "",
                "address1": "52 alma street",
                "contactDetails": [
                    {
                        "contactChannel": "Email",
                        "contactValue": "email@email.com"
                    }
                ],
                "stateCode": null
            },
        },
        "shippingCustomer": {
            "title": "Mr",
            "surname": "Smith",
            "referenceNumber": null,
            "otherNames": null,
            "forename": "Firstname",
            "dateOfBirth": "0001-01-01T00:00:00",
            "customerAddress": {
                "psCode": null,
                "postCode": "nw5 3dh",
                "organisation": null,
                "jobTitle": null,
                "department": null,
                "county": "",
                "countryCode": "GBR",
                "town": "london",
                "country": "United Kingdom",
                "companyName": null,
                "communicationPreference": null,
                "addressCode": "01",
                "address3": "",
                "address2": "",
                "address1": "52 alma street",
                "contactDetails": [
                    {
                        "contactChannel": "Email",
                        "contactValue": "email@email.com"
                    }
                ],
                "stateCode": null
            }
        ,
      
    }
    
});
```