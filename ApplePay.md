# Apple Pay

## Summary

If you are using [plans](https://github.com/CDSGlobalUK/3DSDocumentation/wiki/plans), you need to speak to your client manager to turn on Apple Pay Support.

Once Apple Pay has been configured you will be able to offer Apple Pay to your customers.

## Apple Pay Rules

There are various guide lines and rules in relation to Apple Pay.

1. Apple Pay must be offered above other payment methods, so in the case of our widget it will appear about the credit card details.
2. Apple Pay has limited styling options, please see [here](https://developer.apple.com/documentation/apple_pay_on_the_web/displaying_apple_pay_buttons_using_css/styling_the_apple_pay_button_using_css) to see what can be changed.  
3. You can speak to your client manager on changing the styling for the Apple Pay button, or request access to our Infinity System, where you will be able to manage Apple Pay button as well as Merchant certificates.
4. It will only work on Safari 14 and above
5. It will only work if a wallet is configured in the Apple Device and a credit card has been added to that Wallet.

## Apple Pay with Credit Card Payments

The default mode for Apple Pay, is to appear above the normal credit card payment controls once the widget loads.

You do not need to do anything other than configure Apple Pay and get it turned on, for all credit card based plans it will then appear (subject to the rules above).

## Apple Pay As a standalone

In standalone mode, you are able to place Apple Pay (and in fact any digital wallet), anywhere in your journey.

This is possible due Billing and Shipping details not being needed for an Apple Pay order.  Apple will send us the customer details and we are able to create the order directly from what Apple sends us.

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
        "externalProductId": "", //only needed for external integrations, such as Zephr
        currency: "GBP", // The currency of the item you want to purchase
        countryCode: "GBR",// the Country code, could be taken from the browser local
        quantity: 1 // number of items purchasing
    });
 ```   

That is all that is needed to load the widget in standalone mode, again with the rules above applying.
