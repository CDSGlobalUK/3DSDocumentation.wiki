# Web Order Library SDK

## Introduction
The SDK can be downloaded from [WebOrder SDK](https://www.nuget.org/packages/CDSGlobal.Infinity.WebOrderLibrary/), there are two version available:-

- .Net Core 3.1 Library [.Net Core 3.1 ](https://www.nuget.org/packages/CDSGlobal.Infinity.WebOrderLibrary/)
- .Net 4.6 Library [.Net 4](https://www.nuget.org/packages/CDSGlobal.Infinity.WebOrderLibrary.Net4/)

The SDK has various helper methods as well as allowing you to deserialize and serialize the payloads that are sent and received from the 3DS javascript libraries.

Using the SDK allows for validation of the payload on the server so that you can react to setup issues before initializing the 3DS widget.

> NOTE:- Validation still occurs within the 3DS widget regardless of whether you use the helper methods in the SDK, but those happen client side and you would have to react to the results within the javascript events, these methods are supplied for convenience.

## Configuration

Use the Nuget Manager in Visual Studio to Add CDSGlobal.WebOrderLibrary latest Nuget package

## How to use it

- Use the Nuget Manager in Visual Studio to Add CDSGlobal.WebOrderLibrary latest Nuget package
- If a change is made to this package, you will need to go to Infinity, 3DS2.0 and update the pacakges
- Note that if you are using this package in another system you can update it there as well.

## Name Space
```csharp
CDSGlobal.WebOrderLibrary.WebOrders
```

## Included Classes
```csharp
public class WebOrder
```
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; > Further information for [WebOrder Class](https://cdsglobaluk.github.io/3DSDocumentation/html/AllMembers.T-CDSGlobal.WebOrderLibrary.WebOrders.WebOrder.htm) 

```csharp
public class WebOrderItem
```
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; > Further information for [WebOrderItem](https://cdsglobaluk.github.io/3DSDocumentation/html/AllMembers.T-CDSGlobal.WebOrderLibrary.WebOrders.WebOrderItem.htm)
```csharp
public class WebCustomer
```
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; > Further information for [WebCustomer](https://cdsglobaluk.github.io/3DSDocumentation/html/AllMembers.T-CDSGlobal.WebOrderLibrary.WebOrders.WebCustomer.htm)
```csharp
public class WebOrderSKU
```
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; > Further information for [WebOrderSKU](https://cdsglobaluk.github.io/3DSDocumentation/html/AllMembers.T-CDSGlobal.WebOrderLibrary.WebOrders.WebOrderSKU.htm)
```csharp
public class WebPayment
```
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; > Further information for [WebPayment](https://cdsglobaluk.github.io/3DSDocumentation/html/AllMembers.T-CDSGlobal.WebOrderLibrary.Responses.WebOrderResponse.htm)
```csharp
public class WebOrderResponse
```
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; > Further information for [WebOrderResponse](https://cdsglobaluk.github.io/3DSDocumentation/html/AllMembers.T-CDSGlobal.WebOrderLibrary.WebOrders.WebOrderSKU.htm)



## Included Enums

- public enum [UserFlags](https://cdsglobaluk.github.io/3DSDocumentation/html/T-CDSGlobal.WebOrderLibrary.WebOrders.Enums.UserFlags.htm)
- public enum [OrderType](https://github.com/CDSGlobalUK/3DSDocumentation/wiki/OrderType)
- public enum [PaymentMethods](https://github.com/CDSGlobalUK/3DSDocumentation/wiki/paymentmethods)
- public enum [ResponseMessage](https://cdsglobaluk.github.io/3DSDocumentation/html/T-CDSGlobal.WebOrderLibrary.WebOrders.Enums.ResponseMessage.htm)
- public enum [WebProductType](https://github.com/CDSGlobalUK/3DSDocumentation/wiki/WebProductType)


