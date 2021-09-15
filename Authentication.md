# Authentication

The 3DS widget has to be Authenticated by Bearer Token, all communications to the Javascript library require a bearer token to be sent in.

To make it more convenient when using the widget, you only need to supply the Bearer token in the configuration stage, the token will then be used for that session.

> NOTE : the token will expire after 20 minutes, so if your customer or journey takes longer than this, you will need to get a new bearer token and re-configure the widget.

## Methods Of Getting the Token

### Option 1 - Web API:-

If you wish to use the Web API to generate the bearer token for situations where your programming language is not .NET then you can use our WebAPI to achieve the same results as the SDK.

The WebApi required the same parameters, minus the environment, but you will need to pass them in the HTTP header.

|Environment|Endpoint|
|--- |--- |
|Testing|https://sltesting.cdsglobal.co.uk/3dsecure/api/authentication/get-authentication-token|
|Staging|https://slstaging.cdsglobal.co.uk/3dsecure/api/authentication/get-authentication-token|
|Production|https://sl.cdsglobal.co.uk/3dsecure/api/authentication/get-authentication-token|

<br />

```http
GET /3dsecure/api/Authentication/GenerateToken HTTP/1.1
Host: slstaging.cdsglobal.co.uk
Username: CDSCheckout.STG.API
SecretKey: 9d0dc3a5-e976-49f2-9e00-c0f3c93b8a06
PublisherCode: PUBCODE
Authorization: Basic XXXXXXXXX
```

As you can see from the above example this API requires Basic Authentication, these details are your username and password as supplied by CDS Global for the relevant environment

</br>

### Response 
The response from this method is a string, it will contain the Bearer Token which you can then use when initialising the widget, **remember that this token is only valid for 20 minutes.**

<br />

> NOTE:- If you supply incorrect data you will still receive a bearer token in response from the method, but this token will not authenticate with the widget if used. If you supply invalid credentials you will receive a HTTP 403 error code.

<br />

### Option 2 - SDK:-

If you wish to use the SDK, then you will need to download the version that matches your code base.

<br />

> NOTE: At present we only support .Net Core 3.1 and .Net 4.6, we currently have no plans for SDK's for other languages
> 
<br />

See [here](https://github.com/CDSGlobalUK/3DSDocumentation/wiki/sdk) for the relevant information on where to get the Nuget packages for the SDK.

The method that you need to call can be located in the namespace **CDSGlobal.WebOrderLibrary.Helpers**

The method is a static method called **GenerateTokenAsync**

The interface for this method is as below

```csharp
public async static Task<string> GenerateTokenAsync(string publisherCode, string secretKey, string userName, string password, CdsEnviroment environment)
```

See [further information](https://cdsglobaluk.github.io/3DSDocumentation/html/M-CDSGlobal.WebOrderLibrary.Helpers.Token.GenerateTokenAsync.htm) for more details on the method

Where:-
- PublisherCode is the publisher code that relates to the client you are working with, this code will be supplied by CDS Global
- secretKey is a key that you must supply along with the publisher code, username and password, it only works with the configured combination
- username will be supplied to you by CDS Global
- password will also be supplied to you by CDS Global
- environment is an enum of 
  
  ```csharp
   public enum CdsEnviroment
    {
        Dev,
        Testing,
        Staging,
        Production
    }
    ```
 
> Please contact your client manager to receive the above details.  The credentials are given will be for a specific environment, you will receive credentials for each environment.

> NOTE:- If you supply incorrect data you will still receive a bearer token in response from the method, but this token will not authenticate with the widget if used.

### Response 
The response from this method is a string, it will contain the Bearer Token which you can then use when initialising the widget, **remember that this token is only valid for 20 minutes.**





