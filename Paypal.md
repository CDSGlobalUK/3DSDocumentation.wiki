# PayPal 

## Summary
If you are using [plans](https://github.com/CDSGlobalUK/3DSDocumentation/wiki/plans), you need to speak to your client manager to turn on PayPal Support.

Once PayPal has been configured you will be able to offer PayPal to your customers.

## PayPal Rules

Paypal that is offered along side a credit card offer requires no extra changes at your end, this is because in this mode you will be required to supply the customers billing details directly to the widget before it is loaded on to the screen.

If you want to use PayPal express, ie offer PayPal anywhere in your journey and NOT send any customer details to the widget you will need to speak to your PayPal representive.

By default Paypal do NOT send the customers billing details back to to the merchant, they will only send the shipping details.

Too switch on PayPal sending back billing details (which would be needed for express mode) you will need to contact PayPal directly and ask them too turn on the sending of billing details back to the merchant.  They will ask for justification in turning on this feature from their end.

Once you have confirmed PayPal have turned this feature on you will be able to use PayPal Express checkout anywhere in your journey.

## PayPal with Credit Card Payments

The default mode for PayPal, is to appear above the normal credit card payment controls once the widget loads.

You do not need to do anything other than configure PayPal and get it turned on, for all credit card based plans it will then appear (subject to the rules above).

## PayPal As a standalone

In standalone mode, you are able to place PayPal (and in fact any digital wallet), anywhere in your journey.

This is possible due Billing and Shipping details not being needed for an PayPal order.  PayPal will send us the customer details and we are able to create the order directly from what PayPal sends us.

This allows great flexibility in where you place the widget, as you can then do it pre-any information gathering and directly on your offer, greatly streamlining any journey.

### Widget Config Standalone Digital Wallet

Follow the same setup rules you would have followed for [plans](https://github.com/CDSGlobalUK/3DSDocumentation/wiki/plans), but where you would have sent a larger data payload a lot simpler version is needed.

In the widget Config set this properties

```javascript
 digitalWalletStandalone: true,
 pushDirectToAdvantage: true

 ```

 By default the widget will be injected into a HTML called DigitalWalletContainer, if you do not want it to inject into that Id, you can set on yourself such as below


```javascript
 digitalWalletStandalone: true,
 pushDirectToAdvantage: true
 digitalWalletContainer: 'testdiv'
 ```

 Next for the data payload, you can use this syntax on a plan Id

 ```JAVASCRIPT
  var datatoLoad = JSON.stringify({
        planId: 3228,  //Plan Id for the offer you are purchasing
        "externalProductId": "", //only needed for external integrations
        currency: "GBP", // The currency of the item you want to purchase
        countryCode: "GBR",// the Country code, could be taken from the browser local
        quantity: 1 // number of items purchasing
    });
 ```   

That is all that is needed to load the widget in standalone mode, again with the rules above applying.
