# Advanced Techniques

## Injection of "Pay" Button

By default CDS Global manages the "Pay Now" button, but you are able to inject your own button into the widget to allow you to control the text/styling and default actions that occur on the button.

### Configuration

All you need to do to assign your own button or HTML element to the widget is use

```javascript
    payButtonInjected = $(MyPaymentButton);
```

Which can be configured in the [Configuration](https://github.com/CDSGlobalUK/3DSDocumentation/wiki/Configuration) method of the widget, once you do this, we will unbind our on click handlers and allow you to assign your own client handlers in your javascript to manage what happens on the click.

### Initialising Payment Journey
Bare in mind that once you do this, the capture of payment details that use to be bound to the default button will no longer fire, and hence you will need to call methods with in the Javascript Library yourself to initialise the payment journey.

This can be achieved by calling `MethodNameHere` from within your own event handler.

# MORE TO FOLLOW

here