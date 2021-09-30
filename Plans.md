# Plans

## Summary

The CDS Global widget also supports a more streamlined version of initiaslising the payment widget.

This method allows you as a developer to only supply the customers billing address, shipping address and a "plan Id".

The plan Id corresponds to a set of data that we at CDS manage and explodes all of the relevant information out into the widget so that you do not have to manage it.

Items, such as promotion code, price and currency are all held behind the plan id.

Plans that you have access too can also be queried through our WebApi so that you can manage the and sync the details to your own platform

### Configuration

There are two ways to construct the payload that needs to be sent to the widget, one being part of the javascript library, the other by using CDS Globals SDK, below you will find before methods of payload construction


- [Javascript](#Payload Construction (Javascript))
- SDK
  
#### Payload Construction (Javascript)
```javascript
var datatoLoad = JSON.stringify({
    planId: 9,
    Order: {
        quantity: 1,
        "publisherCode" : "TABL",
        "billingCustomer": {
            "title": "Mr",
            "surname": "harris",
            "referenceNumber": null,
            "otherNames": null,
            "forename": "Jonathan",
            "dataProtectionQuestionnaire": null,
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
                        "contactValue": "jonathangeraldharris@icloud.com"
                    }
                ],
                "stateCode": null
            },
        },
        "shippingCustomer": {
            "title": "Mr",
            "surname": "harris",
            "referenceNumber": null,
            "otherNames": null,
            "forename": "Jonathan",
            "dataProtectionQuestionnaire": null,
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
                        "contactValue": "jonathangeraldharris@icloud.com"
                    }
                ],
                "stateCode": null
            }
        ,
      
    }
    
});
```