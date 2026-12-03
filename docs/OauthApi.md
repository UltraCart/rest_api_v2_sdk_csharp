# com.ultracart.admin.v2.Api.OauthApi

All URIs are relative to *https://secure.ultracart.com/rest/v2*

Method | HTTP request | Description
------------- | ------------- | -------------
[**OauthAccessToken**](OauthApi.md#oauthaccesstoken) | **POST** /oauth/token | Exchange authorization code for access token.
[**OauthDeviceAuthorize**](OauthApi.md#oauthdeviceauthorize) | **POST** /oauth/device/authorize | Initiate a device authorization flow.
[**OauthMe**](OauthApi.md#oauthme) | **GET** /oauth/me | Identify the merchant account this access token belongs to.
[**OauthRevoke**](OauthApi.md#oauthrevoke) | **POST** /oauth/revoke | Revoke this OAuth application.



## OauthAccessToken

> OauthTokenResponse OauthAccessToken (string clientId, string grantType, string code = null, string redirectUri = null, string refreshToken = null, string deviceCode = null)

Exchange authorization code for access token.

The final leg in the OAuth process which exchanges the specified access token for the access code needed to make API calls. 


### Example

```csharp
using System.Web;
using com.ultracart.admin.v2.Api;
using com.ultracart.admin.v2.Model;

namespace SdkSample.oauth
{
    public class OauthAccessToken
    {
        /*
         * The first step in implementing an OAuth authorization to your UltraCart Developer Application is
         * creating a Client ID and Secret. See the following doc for instructions on doing so:
         * https://ultracart.atlassian.net/wiki/spaces/ucdoc/pages/3488907265/Developer+Applications+-+Creating+a+Client+ID+and+Secret+for+an+OAuth+Application
         * 
         * The second step is to construct an authorize url for your customers to follow and authorize your application.
         * See the oauthAuthorize.php for an example on constructing that url.
         * 
         * This method, OAuth.oauthAccessToken() will be called from within your redirect script, i.e. that web page the
         * customer is redirected to by UltraCart after successfully authorizing your application.
         * 
         * This example illustrates how to retrieve the code parameter and exchange it for an access_token and refresh_token.
         * 
         * Once you have your Client ID and Secret created, our OAuth security follows the industry standards.
         * 1. Construct an authorize url for your customers.
         * 2. Your customers will follow the link and authorize your application.
         * 3. Store their oauth credentials as best fits your application.
         * 
         * Parameters this script should expect:
         * code -> used to exchange for an access token
         * state -> whatever you passed in your authorize url
         * error -> if you have a problem with your application configure. Possible values are:
         *     invalid_request -> your authorize url has expired
         *     access_denied -> user said 'no' and did not grant access.
         * 
         * Parameters you will use to retrieve a token:
         * code -> the value provided as a query parameter from UltraCart, required if grant_type is 'authorization_code'
         * client_id -> your client id (see doc link at top of this file)
         * grant_type -> 'authorization_code' or 'refresh_token'
         * redirect_url -> The URI that you redirect the browser to start the authorization process
         * refresh_token -> if grant_type = 'refresh_token', you have to provide the refresh token. makes sense, yes?
         * 
         * See OauthTokenResponse for fields that are returned from this call.
         * All SDKs have the same field names with slight differences in capitalization and underscores.
         * https://github.com/UltraCart/rest_api_v2_sdk_csharp/blob/master/src/com.ultracart.admin.v2/Model/OauthTokenResponse.cs
         */
        public static void Execute()
        {
            string clientId = "5e31ce86e17f02015a35257c47151544";  // this is given to you when you create your application (see the doc link above)
            string grantType = "authorization_code";
            string redirectUrl = "https://www.mywebsite.com/oauth/redirect_here.php";
            string state = "denmark";  // this is whatever you used when you created your authorize url (see oauthAuthorize.php)

            // Note: You'll need to implement your own method to get the code from query parameters
            string code = HttpContext.Current.Request.QueryString["code"];
            string refreshToken = null;

            OauthApi oauthApi = new OauthApi(Constants.ApiKey);
            OauthTokenResponse apiResponse = oauthApi.OauthAccessToken(clientId, grantType, code, redirectUrl, refreshToken);

            // apiResponse is an OauthTokenResponse object
            string newRefreshToken = apiResponse.RefreshToken;
            string expiresIn = apiResponse.ExpiresIn;
        }
    }
}
```


### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **clientId** | **string**| The OAuth application client_id. | 
 **grantType** | **string**| Type of grant | 
 **code** | **string**| Authorization code received back from the browser redirect | [optional] 
 **redirectUri** | **string**| The URI that you redirect the browser to start the authorization process | [optional] 
 **refreshToken** | **string**| The refresh token received during the original grant_type&#x3D;authorization_code that can be used to return a new access token | [optional] 
 **deviceCode** | **string**| The device code received from /oauth/device/authorize | [optional] 

### Return type

[**OauthTokenResponse**](OauthTokenResponse.md)

### Authorization

[ultraCartBrowserApiKey](../README.md#ultraCartBrowserApiKey), [ultraCartOauth](../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: application/x-www-form-urlencoded
- **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful response |  -  |
| **400** | Status Code 400: bad request input such as invalid json |  * UC-REST-ERROR - Contains human readable error message <br>  |
| **500** | Status Code 500: any server side error.  the body will contain a generic server error message |  * UC-REST-ERROR - Contains human readable error message <br>  |

[[Back to top]](#)
[[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## OauthDeviceAuthorize

> OauthDeviceAuthorizationResponse OauthDeviceAuthorize (string clientId, string scope)

Initiate a device authorization flow.

Initiates the device authorization flow by returning a device code and user code. The device displays the user code to the merchant, who visits the verification URI to approve the request. RFC 8628. 


### Example

```csharp
using System;
using System.Reflection;
using com.ultracart.admin.v2.Api;
using com.ultracart.admin.v2.Model;

namespace SdkSample.oauth
{
    public class OauthDeviceAuthorize
    {
        /*
         * OauthDeviceAuthorize starts an RFC 8628 device authorization flow for your UltraCart Developer
         * Application.  Use it for devices or tools that cannot host a browser redirect (command line tools,
         * desktop apps, hardware).
         *
         * 1. OauthDeviceAuthorize -> returns a device_code and a user_code.
         * 2. Display the user_code to the merchant, who visits verification_uri (or verification_uri_complete)
         *    and approves the request.
         * 3. Poll OauthAccessToken with grant_type 'urn:ietf:params:oauth:grant-type:device_code' and the
         *    device_code, waiting 'interval' seconds between attempts, until an access token is issued.
         *
         * Parameters:
         * clientId -> your OAuth application client_id (see the doc link below).
         * scope -> the application-level scope, for example 'crm' or 'ultraship'.
         *
         * Caveats:
         * - This call creates a pending device authorization on the server.  The device_code and user_code
         *   expire after expires_in seconds.
         *
         * The first step in implementing an OAuth authorization to your UltraCart Developer Application is
         * creating a Client ID and Secret. See the following doc for instructions on doing so:
         * https://ultracart.atlassian.net/wiki/spaces/ucdoc/pages/3488907265/Developer+Applications+-+Creating+a+Client+ID+and+Secret+for+an+OAuth+Application
         */
        public static void Execute()
        {
            Console.WriteLine("--- " + MethodBase.GetCurrentMethod()?.DeclaringType?.Name + " ---");

            string clientId = "5e31ce86e17f02015a35257c47151544"; // this is given to you when you create your application (see the doc link above)
            string scope = "crm";

            try
            {
                OauthApi oauthApi = new OauthApi(Constants.ApiKey);

                OauthDeviceAuthorizationResponse apiResponse = oauthApi.OauthDeviceAuthorize(clientId, scope);

                string deviceCode = apiResponse.DeviceCode; // keep this private, you poll OauthAccessToken with it
                string userCode = apiResponse.UserCode; // show this to the merchant
                string verificationUri = apiResponse.VerificationUri;
                string verificationUriComplete = apiResponse.VerificationUriComplete; // the uri with the user code pre-filled
                int expiresIn = apiResponse.ExpiresIn; // seconds until the codes expire
                int interval = apiResponse.Interval; // minimum seconds to wait between polling requests

                Console.WriteLine($"Visit {verificationUri} and enter the code {userCode}");
                Console.WriteLine($"Or visit {verificationUriComplete}");
            }
            catch (Exception ex)
            {
                Console.WriteLine($"Error: {ex.Message}");
                Console.WriteLine(ex.StackTrace);
            }
        }
    }
}
```


### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **clientId** | **string**| The OAuth application client_id. | 
 **scope** | **string**| The application-level scope (e.g., crm, ultraship). | 

### Return type

[**OauthDeviceAuthorizationResponse**](OauthDeviceAuthorizationResponse.md)

### Authorization

[ultraCartBrowserApiKey](../README.md#ultraCartBrowserApiKey), [ultraCartOauth](../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: application/x-www-form-urlencoded
- **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful response |  -  |
| **400** | Status Code 400: bad request input such as invalid json |  * UC-REST-ERROR - Contains human readable error message <br>  |
| **500** | Status Code 500: any server side error.  the body will contain a generic server error message |  * UC-REST-ERROR - Contains human readable error message <br>  |

[[Back to top]](#)
[[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## OauthMe

> void OauthMe ()

Identify the merchant account this access token belongs to.

Returns the UltraCart merchant account that authorized your application, along with the permissions that were granted.  Call it immediately after exchanging your authorization code so you can display the connected account to your user and map it within your own system.  Any OAuth access token may call this endpoint regardless of the permissions it holds.  The granted permissions are the ones the merchant approved, which may be narrower than the permissions your application currently requests, because permissions are recorded when the merchant authorizes and do not change afterwards.  If you add a permission to your application, already connected merchants keep the permissions they originally approved until they authorize again, so read this list rather than assuming your application's configured permissions. 


### Example

```csharp
using System;
using System.Reflection;
using com.ultracart.admin.v2.Api;

namespace SdkSample.oauth
{
    public class OauthMe
    {
        /*
         * OauthMe identifies the UltraCart merchant account that authorized your Developer Application, along
         * with the permissions that were granted.  Call it right after exchanging your authorization code (see
         * OauthAccessToken.cs) so you can show the connected account to your user and map it in your system.
         *
         * This call takes no parameters and is read-only.
         *
         * Caveats:
         * - This endpoint requires an OAuth access token.  Any OAuth access token may call it regardless of the
         *   permissions it holds.  A simple API key is not accepted, so configure your api client with the
         *   access token returned by OauthAccessToken before calling it.
         * - The granted permissions are the ones the merchant approved when they authorized your application.
         *   They may be narrower than what your application requests today, so read this list rather than
         *   assuming your configured permissions.
         * - The SDK declares no response model for this call, so the method returns void.  The JSON body is
         *   only visible in the raw HTTP response.
         *
         * The first step in implementing an OAuth authorization to your UltraCart Developer Application is
         * creating a Client ID and Secret. See the following doc for instructions on doing so:
         * https://ultracart.atlassian.net/wiki/spaces/ucdoc/pages/3488907265/Developer+Applications+-+Creating+a+Client+ID+and+Secret+for+an+OAuth+Application
         */
        public static void Execute()
        {
            Console.WriteLine("--- " + MethodBase.GetCurrentMethod()?.DeclaringType?.Name + " ---");

            try
            {
                OauthApi oauthApi = new OauthApi(Constants.ApiKey);

                oauthApi.OauthMe();

                Console.WriteLine("OauthMe call succeeded.");
            }
            catch (Exception ex)
            {
                Console.WriteLine($"Error: {ex.Message}");
                Console.WriteLine(ex.StackTrace);
            }
        }
    }
}
```


### Parameters

This endpoint does not need any parameter.

### Return type

void (empty response body)

### Authorization

[ultraCartOauth](../README.md#ultraCartOauth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** |  |  -  |
| **401** | Status Code 401: invalid credentials supplied |  * UC-REST-ERROR - Contains human readable error message <br>  |
| **410** | Status Code 410: Your authorized application has been disabled by UltraCart |  * UC-REST-ERROR - Contains human readable error message <br>  |
| **429** | Status Code 429: you have exceeded the allowed API call rate limit for your application. |  * UC-REST-ERROR - Contains human readable error message <br>  |
| **500** | Status Code 500: any server side error.  the body will contain a generic server error message |  * UC-REST-ERROR - Contains human readable error message <br>  |

[[Back to top]](#)
[[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## OauthRevoke

> OauthRevokeSuccessResponse OauthRevoke (string clientId, string token)

Revoke this OAuth application.

Revokes the OAuth application associated with the specified client_id and token. 


### Example

```csharp
using com.ultracart.admin.v2.Api;
using com.ultracart.admin.v2.Model;

namespace SdkSample.oauth
{
    public class OauthRevoke 
    {
        /*
         * This is a last feature of the UltraCart OAuth Security Implementation.
         * oauthRevoke is used to kill an access token.
         * Call this method when a customer desires to terminate using your Developer Application.
         *
         * The first step in implementing an OAuth authorization to your UltraCart Developer Application is
         * creating a Client ID and Secret. See the following doc for instructions on doing so:
         * https://ultracart.atlassian.net/wiki/spaces/ucdoc/pages/3488907265/Developer+Applications+-+Creating+a+Client+ID+and+Secret+for+an+OAuth+Application
         */
        public static void Execute()
        {
            string clientId = "5e31ce86e17f02015a35257c47151544";  // this is given to you when you create your application (see the doc link above)
            string accessToken = "123456789012345678901234567890"; // this is stored by your application somewhere somehow.

            OauthApi oauthApi = new OauthApi(Constants.ApiKey);
            OauthRevokeSuccessResponse apiResponse = oauthApi.OauthRevoke(clientId, accessToken);

            // apiResponse is an OauthRevokeSuccessResponse object
            bool successful = apiResponse.Successful;
            string message = apiResponse.Message;
        }
    }
}
```


### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **clientId** | **string**| The OAuth application client_id. | 
 **token** | **string**| The OAuth access token or refresh token that is to be revoked. | 

### Return type

[**OauthRevokeSuccessResponse**](OauthRevokeSuccessResponse.md)

### Authorization

[ultraCartBrowserApiKey](../README.md#ultraCartBrowserApiKey), [ultraCartOauth](../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: application/x-www-form-urlencoded
- **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful response |  -  |
| **400** | Status Code 400: bad request input such as invalid json |  * UC-REST-ERROR - Contains human readable error message <br>  |
| **500** | Status Code 500: any server side error.  the body will contain a generic server error message |  * UC-REST-ERROR - Contains human readable error message <br>  |

[[Back to top]](#)
[[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

