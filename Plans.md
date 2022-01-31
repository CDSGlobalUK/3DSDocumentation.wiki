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
            "billingCurrency": "GBP",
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

## Widget Initialisation

Include the Javascript library in the page or content for where you wish to have the payment widget

```Javascript
<script src="https://sltesting.cdsglobal.co.uk/3dsecure/js/3DSecure.min.js"></script>
```

### Call the configure Method.

Manadatory Properties
- Setup up CDS Widget, use the correct publisher Code.
- publisherCode             :   the code of the publisher you are ordering from
- jwtToken                  :   the token that you generated as part of the                 authentication,see  https://github.com/CDSGlobalUK/3DSDocumentation/wiki/Authentication            
- isPlan                    : should be set to true
  
Optional Parameters

- argStyleSheet             :   this takes either a styesheet object or a string with all the styles in, this can be used to customise the look and feel of the widget, by
                              default it will use the CDS stylesheet
- cardContainer : If left blank will default too CardEntryUI, other wise the Id of your HTML element
- payLoad : you can load the order payload here, or leave this empty and load it once you know that the widget has intialised correctly

```Javascript

CDSPaymentWidget.configure({
    publisherCode: "TABL",
    jwtToken: '@Model.jwtToken',
    cancelUrl: "Https://www.google.co.uk",

    returnUrl: "Https://www.google.co.uk",
    logLevel: "verbose",
    isPlan: true,
    cardContainer: someHtmlElement


});
```

### Monitor for Widget Events

All methods and events with in the widget are asynchronisous, so you will have to call a method and monitor the events queue to get the response from the method call.

Widget Configured Event
--------------------------------------------------

You need to monitor the event `JWTConfigured` so that you are aware of when the widget is ready to be used, in the configured event, you need to load the payload (if not done as part of the configuration) and then call the `encrypt` method.

See [JWTConfigured Event](https://github.com/CDSGlobalUK/3DSDocumentation/wiki/3DSecure.js#Events) for the events that you need to Monitor, but using the basic example below means that you know that the Config has been setup correctly and you now have a Token that can be used for further calls.

```Javascript
//This event will fire when the configuration has been setup correctly
CDSPaymentWidget.on("JWTConfigured", function (event) {
    if (event.detail.payload !== undefined) {
        //Load your payload here
        datatoLoad = JSON.stringify(event.detail.payload);
    }
    //Encrypt the payload with the token that has come back from the event
    CDSPaymentWidget.encrypt(datatoLoad, event.detail.data.token)
});
```


Widget PayloadEncrypted Event
--------------------------------------------------

See [Encrypted Event](https://github.com/CDSGlobalUK/3DSDocumentation/wiki/3DSecure.js#PayloadEncrypted) for the events that you need to Monitor, but using the basic example below means that you know that the Config and the encrypt method has been called.

Within this event, you need to call the validate method, this will validate your payload and return any errors due to validation

```javascript
 //This event will fire when you have call the Encrpyt method and return the encrpyted data with the token, this can be then used to load the payment widget
CDSPaymentWidget.on("PayloadEncrypted", function (event) {
    CDSPaymentWidget.validate(event.detail.data.data, event.detail.data.token);
});
```

Its best to monitor this event, and then check the returned object for errors, if you receive errors then deal with them in your application. The errors can be de-serialized in to a List of ErrorResponses that is available in the SDK.

If no errors are received you can move on to the next steps.

You can also validate the payload from the SDK before you send it the the javascript library, once you have constructed the WebOrder object, you can call object.Validate(), which will validate the payload in your server code.

Load The Encrypted Payload Into The Widget
--------------------------------------------------

Now that we have setup the widget and the payloads, we can now load the Widget into your application, this can be done with one API call.

The API call to load the widget into the your supplied element is called load, it takes two parameters, one being the encrypted payload and the other being the token that you have been using in the previous steps.

  `CDSPaymentWidget.load(encryptedPayload, token);`

Its is recommended that you do this from the Payloadvalidated event such as:-

  
```javascript
CDSPaymentWidget.on("PayloadValidated", function (event) {
     if (event.detail.data.errors !== null && event.detail.data.errors!=="\[\]") {
            $('#result').val(event.detail.data.errors);

           //Handle errors here
        }
        else {
            CDSPaymentWidget.load(event.detail.data.data, event.detail.data.token);
        }
  });
```

Payment Widget Completion
--------------------------------------------------

 Setup this event in your code to capture the result of the payment widget, we will handle the errors that relate to any card failures

You will be able to interigate the event.detail object to see the orginal order with a success or failure plus the various customer and subscription reference numbers

 ```javascript
CDSPaymentWidget.on("PaymentComplete", function (event) {
    $('#result').val(JSON.stringify(event.detail));
 ```
 > See [Event Reference](https://github.com/CDSGlobalUK/3DSDocumentation/wiki/3DSecure.js#events) for more details on events.