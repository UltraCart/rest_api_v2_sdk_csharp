# com.ultracart.admin.v2.Api.AffiliateApi

All URIs are relative to *https://secure.ultracart.com/rest/v2*

Method | HTTP request | Description
------------- | ------------- | -------------
[**DeleteAffiliate**](AffiliateApi.md#deleteaffiliate) | **DELETE** /affiliate/affiliates/{affiliate_oid} | Delete an affiliate
[**GetAffiliate**](AffiliateApi.md#getaffiliate) | **GET** /affiliate/affiliates/{affiliate_oid} | Retrieve an affiliate
[**GetAffiliatesByQuery**](AffiliateApi.md#getaffiliatesbyquery) | **POST** /affiliate/affiliates/query | Retrieve affiliates
[**GetClicksByQuery**](AffiliateApi.md#getclicksbyquery) | **POST** /affiliate/clicks/query | Retrieve clicks
[**GetLedgersByQuery**](AffiliateApi.md#getledgersbyquery) | **POST** /affiliate/ledgers/query | Retrieve ledger entries
[**InsertAffiliate**](AffiliateApi.md#insertaffiliate) | **POST** /affiliate/affiliates | Insert an affiliate
[**SendAffiliateWelcomeEmail**](AffiliateApi.md#sendaffiliatewelcomeemail) | **POST** /affiliate/affiliates/{affiliate_oid}/welcome_email | Send a welcome email to an affiliate
[**UpdateAffiliate**](AffiliateApi.md#updateaffiliate) | **PUT** /affiliate/affiliates/{affiliate_oid} | Update an affiliate



## DeleteAffiliate

> void DeleteAffiliate (int affiliateOid)

Delete an affiliate

Delete an affiliate on the UltraCart account.  The affiliate is disabled within the active affiliate program; their ledger and click history is preserved. 


### Example

```csharp
using System;
using com.ultracart.admin.v2.Api;
using com.ultracart.admin.v2.Model;

namespace SdkSample.affiliate
{
    public class DeleteAffiliate
    {
        /*
         * deleteAffiliate disables an affiliate within the active affiliate program (a soft delete). The
         * affiliate's click and ledger history is preserved; they simply stop appearing in the default
         * active-only listings.
         *
         * To stay self-contained this sample first inserts a throwaway affiliate, then deletes it using the
         * oid returned from the insert. In your own code you would already have the oid.
         * This call changes data. Requires the affiliate_write permission.
         */
        public static void Execute()
        {
            Console.WriteLine("--- " + typeof(DeleteAffiliate).Name + " ---");

            try
            {
                AffiliateApi affiliateApi = new AffiliateApi(Constants.ApiKey);

                // Insert an affiliate so we have something to delete.
                Affiliate affiliate = new Affiliate();
                affiliate.FirstName = "Delete";
                affiliate.LastName = "Sample";
                affiliate.Email = "delete.sample@example.com";
                affiliate.Status = Affiliate.StatusEnum.Active;

                AffiliateResponse insertResponse = affiliateApi.InsertAffiliate(affiliate, null, null);
                int affiliateOid = insertResponse.Affiliate.AffiliateOid;
                Console.WriteLine($"Inserted temporary affiliate, oid = {affiliateOid}");

                // Now disable (soft delete) it.
                affiliateApi.DeleteAffiliate(affiliateOid);
                Console.WriteLine($"Deleted (disabled) affiliate oid = {affiliateOid}");
            }
            catch (Exception ex)
            {
                Console.WriteLine("Error: " + ex.Message);
                Console.WriteLine(ex.StackTrace);
            }
        }
    }
}
```


### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **affiliateOid** | **int**| The affiliate oid to delete. | 

### Return type

void (empty response body)

### Authorization

[ultraCartOauth](../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **204** | No Content |  -  |
| **400** | Status Code 400: bad request input such as invalid json |  * UC-REST-ERROR - Contains human readable error message <br>  |
| **401** | Status Code 401: invalid credentials supplied |  * UC-REST-ERROR - Contains human readable error message <br>  |
| **410** | Status Code 410: Your authorized application has been disabled by UltraCart |  * UC-REST-ERROR - Contains human readable error message <br>  |
| **429** | Status Code 429: you have exceeded the allowed API call rate limit for your application. |  * UC-REST-ERROR - Contains human readable error message <br>  |
| **500** | Status Code 500: any server side error.  the body will contain a generic server error message |  * UC-REST-ERROR - Contains human readable error message <br>  |

[[Back to top]](#)
[[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetAffiliate

> AffiliateResponse GetAffiliate (int affiliateOid, string expand = null)

Retrieve an affiliate

Retrieves a single affiliate using the specified affiliate oid. 


### Example

```csharp
using System;
using System.Collections.Generic;
using com.ultracart.admin.v2.Api;
using com.ultracart.admin.v2.Model;

namespace SdkSample.affiliate
{
    public class GetAffiliate
    {
        /*
         * getAffiliate retrieves a single affiliate by its oid. Use the optional expand parameter to
         * control which child objects are returned.
         *
         * To stay self-contained this sample first queries for an affiliate, then re-reads it by oid. In
         * your own code you would already have the oid.
         * Requires the affiliate_read permission.
         */
        public static void Execute()
        {
            Console.WriteLine("--- " + typeof(GetAffiliate).Name + " ---");

            try
            {
                AffiliateApi affiliateApi = new AffiliateApi(Constants.ApiKey);

                // Find an affiliate to read.
                AffiliateQuery query = new AffiliateQuery();
                query.Status = AffiliateQuery.StatusEnum.Active;
                AffiliatesResponse queryResponse = affiliateApi.GetAffiliatesByQuery(query, 1, 0, "affiliate_oid");

                List<Affiliate> affiliates = queryResponse.Affiliates ?? new List<Affiliate>();
                if (affiliates.Count == 0)
                {
                    Console.WriteLine("No affiliates found to retrieve. Run InsertAffiliate first.");
                    return;
                }

                int affiliateOid = affiliates[0].AffiliateOid;

                AffiliateResponse apiResponse = affiliateApi.GetAffiliate(affiliateOid, null);
                Affiliate affiliate = apiResponse.Affiliate;

                Console.WriteLine($"Affiliate oid {affiliate.AffiliateOid}");
                Console.WriteLine($"  Name:   {affiliate.FirstName} {affiliate.LastName}");
                Console.WriteLine($"  Email:  {affiliate.Email}");
                Console.WriteLine($"  Status: {affiliate.Status}");
            }
            catch (Exception ex)
            {
                Console.WriteLine("Error: " + ex.Message);
                Console.WriteLine(ex.StackTrace);
            }
        }
    }
}
```


### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **affiliateOid** | **int**| The affiliate oid to retrieve. | 
 **expand** | **string**| The object expansion to perform on the result.  See documentation for examples | [optional] 

### Return type

[**AffiliateResponse**](AffiliateResponse.md)

### Authorization

[ultraCartOauth](../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful response |  -  |
| **400** | Status Code 400: bad request input such as invalid json |  * UC-REST-ERROR - Contains human readable error message <br>  |
| **401** | Status Code 401: invalid credentials supplied |  * UC-REST-ERROR - Contains human readable error message <br>  |
| **410** | Status Code 410: Your authorized application has been disabled by UltraCart |  * UC-REST-ERROR - Contains human readable error message <br>  |
| **429** | Status Code 429: you have exceeded the allowed API call rate limit for your application. |  * UC-REST-ERROR - Contains human readable error message <br>  |
| **500** | Status Code 500: any server side error.  the body will contain a generic server error message |  * UC-REST-ERROR - Contains human readable error message <br>  |

[[Back to top]](#)
[[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetAffiliatesByQuery

> AffiliatesResponse GetAffiliatesByQuery (AffiliateQuery affiliateQuery, int? limit = null, int? offset = null, string sort = null)

Retrieve affiliates

Retrieves a group of affiliates from the account based on a query object.  If no parameters are specified, the API call will fail with a bad request error.  Always specify some parameters to limit the scope of the affiliates returned to ones you are truly interested in.  You will need to make multiple API calls in order to retrieve the entire result set since this API performs result set pagination. 


### Example

```csharp
using System;
using System.Collections.Generic;
using com.ultracart.admin.v2.Api;
using com.ultracart.admin.v2.Model;

namespace SdkSample.affiliate
{
    public class GetAffiliatesByQuery
    {
        /*
         * getAffiliatesByQuery returns the affiliates that match the supplied criteria. Every field on the
         * AffiliateQuery is optional, but you must supply at least one; an empty query returns a 400 bad
         * request. Pagination and sort are passed as the limit, offset, and sort parameters.
         *
         * This sample searches for active affiliates and prints the first page of results.
         * Requires the affiliate_read permission.
         */
        public static void Execute()
        {
            Console.WriteLine("--- " + typeof(GetAffiliatesByQuery).Name + " ---");

            try
            {
                AffiliateApi affiliateApi = new AffiliateApi(Constants.ApiKey);

                AffiliateQuery query = new AffiliateQuery();
                query.Status = AffiliateQuery.StatusEnum.Active;

                int limit = 100;
                int offset = 0;
                string sort = "affiliate_oid";

                AffiliatesResponse apiResponse = affiliateApi.GetAffiliatesByQuery(query, limit, offset, sort);

                List<Affiliate> affiliates = apiResponse.Affiliates ?? new List<Affiliate>();
                Console.WriteLine($"Found {affiliates.Count} active affiliate(s)");
                foreach (Affiliate affiliate in affiliates)
                {
                    Console.WriteLine($"  oid {affiliate.AffiliateOid} - {affiliate.FirstName} {affiliate.LastName} <{affiliate.Email}>");
                }
            }
            catch (Exception ex)
            {
                Console.WriteLine("Error: " + ex.Message);
                Console.WriteLine(ex.StackTrace);
            }
        }
    }
}
```


### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **affiliateQuery** | [**AffiliateQuery**](AffiliateQuery.md)| Affiliate query | 
 **limit** | **int?**| The maximum number of records to return on this one API call. (Maximum 200) | [optional] [default to 100]
 **offset** | **int?**| Pagination of the record set.  Offset is a zero based index. | [optional] [default to 0]
 **sort** | **string**| The sort order of the affiliates.  See Sorting documentation for examples of using multiple values and sorting by ascending and descending. | [optional] 

### Return type

[**AffiliatesResponse**](AffiliatesResponse.md)

### Authorization

[ultraCartOauth](../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful response |  -  |
| **400** | Status Code 400: bad request input such as invalid json |  * UC-REST-ERROR - Contains human readable error message <br>  |
| **401** | Status Code 401: invalid credentials supplied |  * UC-REST-ERROR - Contains human readable error message <br>  |
| **410** | Status Code 410: Your authorized application has been disabled by UltraCart |  * UC-REST-ERROR - Contains human readable error message <br>  |
| **429** | Status Code 429: you have exceeded the allowed API call rate limit for your application. |  * UC-REST-ERROR - Contains human readable error message <br>  |
| **500** | Status Code 500: any server side error.  the body will contain a generic server error message |  * UC-REST-ERROR - Contains human readable error message <br>  |

[[Back to top]](#)
[[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetClicksByQuery

> AffiliateClicksResponse GetClicksByQuery (AffiliateClickQuery clickQuery, int? limit = null, int? offset = null, string expand = null)

Retrieve clicks

Retrieves a group of clicks from the account based on a query object.  If no parameters are specified, the API call will fail with a bad request error.  Always specify some parameters to limit the scope of the clicks returned to ones you are truly interested in.  You will need to make multiple API calls in order to retrieve the entire result set since this API performs result set pagination. 


### Example

```csharp
namespace SdkSample.affiliate
{
    public class GetClicksByQuery
    {
        // Please see the README.md in this directory for an explanation on why there are no samples here.
    }
}
```


### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **clickQuery** | [**AffiliateClickQuery**](AffiliateClickQuery.md)| Click query | 
 **limit** | **int?**| The maximum number of records to return on this one API call. (Maximum 10000) | [optional] [default to 10000]
 **offset** | **int?**| Pagination of the record set.  Offset is a zero based index. | [optional] [default to 0]
 **expand** | **string**| The object expansion to perform on the result.  Only option is link. | [optional] 

### Return type

[**AffiliateClicksResponse**](AffiliateClicksResponse.md)

### Authorization

[ultraCartOauth](../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful response |  -  |
| **400** | Status Code 400: bad request input such as invalid json |  * UC-REST-ERROR - Contains human readable error message <br>  |
| **401** | Status Code 401: invalid credentials supplied |  * UC-REST-ERROR - Contains human readable error message <br>  |
| **410** | Status Code 410: Your authorized application has been disabled by UltraCart |  * UC-REST-ERROR - Contains human readable error message <br>  |
| **429** | Status Code 429: you have exceeded the allowed API call rate limit for your application. |  * UC-REST-ERROR - Contains human readable error message <br>  |
| **500** | Status Code 500: any server side error.  the body will contain a generic server error message |  * UC-REST-ERROR - Contains human readable error message <br>  |

[[Back to top]](#)
[[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetLedgersByQuery

> AffiliateLedgersResponse GetLedgersByQuery (AffiliateLedgerQuery ledgerQuery, int? limit = null, int? offset = null, string expand = null)

Retrieve ledger entries

Retrieves a group of ledger entries from the account based on a query object.  If no parameters are specified, the API call will fail with a bad request error.  Always specify some parameters to limit the scope of the ledgers returned to ones you are truly interested in.  You will need to make multiple API calls in order to retrieve the entire result set since this API performs result set pagination. 


### Example

```csharp
namespace SdkSample.affiliate
{
    public class GetLedgersByQuery
    {
        // Please see the README.md in this directory for an explanation on why there are no samples here.
    }
}
```


### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ledgerQuery** | [**AffiliateLedgerQuery**](AffiliateLedgerQuery.md)| Ledger query | 
 **limit** | **int?**| The maximum number of records to return on this one API call. (Maximum 200) | [optional] [default to 100]
 **offset** | **int?**| Pagination of the record set.  Offset is a zero based index. | [optional] [default to 0]
 **expand** | **string**| The object expansion to perform on the result.  Only option is link. | [optional] 

### Return type

[**AffiliateLedgersResponse**](AffiliateLedgersResponse.md)

### Authorization

[ultraCartOauth](../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful response |  -  |
| **400** | Status Code 400: bad request input such as invalid json |  * UC-REST-ERROR - Contains human readable error message <br>  |
| **401** | Status Code 401: invalid credentials supplied |  * UC-REST-ERROR - Contains human readable error message <br>  |
| **410** | Status Code 410: Your authorized application has been disabled by UltraCart |  * UC-REST-ERROR - Contains human readable error message <br>  |
| **429** | Status Code 429: you have exceeded the allowed API call rate limit for your application. |  * UC-REST-ERROR - Contains human readable error message <br>  |
| **500** | Status Code 500: any server side error.  the body will contain a generic server error message |  * UC-REST-ERROR - Contains human readable error message <br>  |

[[Back to top]](#)
[[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## InsertAffiliate

> AffiliateResponse InsertAffiliate (Affiliate affiliate, bool? sendWelcomeEmail = null, string expand = null)

Insert an affiliate

Insert an affiliate on the UltraCart account.  The affiliate is created within the merchant's active affiliate program. 


### Example

```csharp
using System;
using com.ultracart.admin.v2.Api;
using com.ultracart.admin.v2.Model;

namespace SdkSample.affiliate
{
    public class InsertAffiliate
    {
        /*
         * insertAffiliate creates a single affiliate within the merchant's active affiliate program. Only
         * a handful of fields are required to get started; the rest default sensibly (status defaults to
         * Active).
         *
         * This sample inserts a new affiliate and prints the oid assigned by the server.
         * This call changes data. Requires the affiliate_write permission.
         */
        public static void Execute()
        {
            Console.WriteLine("--- " + typeof(InsertAffiliate).Name + " ---");

            Affiliate affiliate = new Affiliate();
            affiliate.FirstName = "Sample";
            affiliate.LastName = "Affiliate";
            affiliate.CompanyName = "Sample Affiliate LLC";
            affiliate.Email = "sample.affiliate@example.com";
            affiliate.City = "Atlanta";
            affiliate.State = "GA";
            affiliate.PostalCode = "30303";
            affiliate.CountryCode = "US";
            affiliate.Status = Affiliate.StatusEnum.Active;

            try
            {
                AffiliateApi affiliateApi = new AffiliateApi(Constants.ApiKey);

                AffiliateResponse apiResponse = affiliateApi.InsertAffiliate(affiliate, null, null);
                Affiliate created = apiResponse.Affiliate;
                Console.WriteLine($"Inserted affiliate, oid = {created.AffiliateOid}");
                Console.WriteLine($"  {created.FirstName} {created.LastName} <{created.Email}>");
            }
            catch (Exception ex)
            {
                Console.WriteLine("Error: " + ex.Message);
                Console.WriteLine(ex.StackTrace);
            }
        }
    }
}
```


### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **affiliate** | [**Affiliate**](Affiliate.md)| Affiliate to insert | 
 **sendWelcomeEmail** | **bool?**| Whether to send a welcome email to the affiliate after it is created.  Defaults to false. | [optional] [default to false]
 **expand** | **string**| The object expansion to perform on the result.  See documentation for examples | [optional] 

### Return type

[**AffiliateResponse**](AffiliateResponse.md)

### Authorization

[ultraCartOauth](../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: application/json; charset=UTF-8
- **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful response |  -  |
| **400** | Status Code 400: bad request input such as invalid json |  * UC-REST-ERROR - Contains human readable error message <br>  |
| **401** | Status Code 401: invalid credentials supplied |  * UC-REST-ERROR - Contains human readable error message <br>  |
| **410** | Status Code 410: Your authorized application has been disabled by UltraCart |  * UC-REST-ERROR - Contains human readable error message <br>  |
| **429** | Status Code 429: you have exceeded the allowed API call rate limit for your application. |  * UC-REST-ERROR - Contains human readable error message <br>  |
| **500** | Status Code 500: any server side error.  the body will contain a generic server error message |  * UC-REST-ERROR - Contains human readable error message <br>  |

[[Back to top]](#)
[[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## SendAffiliateWelcomeEmail

> void SendAffiliateWelcomeEmail (int affiliateOid)

Send a welcome email to an affiliate

Sends a welcome email to the specified affiliate using the welcome letter configured on the merchant's active affiliate program. 


### Example

```csharp
using System;
using com.ultracart.admin.v2.Api;
using com.ultracart.admin.v2.Model;

namespace SdkSample.affiliate
{
    public class SendAffiliateWelcomeEmail
    {
        /*
         * sendAffiliateWelcomeEmail sends a welcome email to the specified affiliate using the welcome letter
         * configured on the merchant's active affiliate program. The only parameter is the affiliate oid.
         * Nothing is returned on success.
         *
         * Caveats:
         * - This sends a real email to the affiliate's email address every time it is called.
         * - Requires the affiliate_write permission.
         * - If you are creating a new affiliate, insertAffiliate accepts an optional send_welcome_email flag
         *   that does the same thing as part of the insert.
         *
         * Replace the affiliate oid below with one of your own. To find one, call getAffiliatesByQuery.
         */
        public static void Execute()
        {
            Console.WriteLine("--- " + typeof(SendAffiliateWelcomeEmail).Name + " ---");

            try
            {
                AffiliateApi affiliateApi = new AffiliateApi(Constants.ApiKey);

                int affiliateOid = 94822;

                affiliateApi.SendAffiliateWelcomeEmail(affiliateOid);
                Console.WriteLine($"Welcome email sent to affiliate oid = {affiliateOid}");
            }
            catch (Exception ex)
            {
                Console.WriteLine("Error: " + ex.Message);
                Console.WriteLine(ex.StackTrace);
            }
        }
    }
}
```


### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **affiliateOid** | **int**| The affiliate oid to send the welcome email to. | 

### Return type

void (empty response body)

### Authorization

[ultraCartOauth](../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **204** | No Content |  -  |
| **400** | Status Code 400: bad request input such as invalid json |  * UC-REST-ERROR - Contains human readable error message <br>  |
| **401** | Status Code 401: invalid credentials supplied |  * UC-REST-ERROR - Contains human readable error message <br>  |
| **410** | Status Code 410: Your authorized application has been disabled by UltraCart |  * UC-REST-ERROR - Contains human readable error message <br>  |
| **429** | Status Code 429: you have exceeded the allowed API call rate limit for your application. |  * UC-REST-ERROR - Contains human readable error message <br>  |
| **500** | Status Code 500: any server side error.  the body will contain a generic server error message |  * UC-REST-ERROR - Contains human readable error message <br>  |

[[Back to top]](#)
[[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## UpdateAffiliate

> AffiliateResponse UpdateAffiliate (int affiliateOid, Affiliate affiliate, string expand = null)

Update an affiliate

Update an affiliate on the UltraCart account.  This is a full replacement of the affiliate; omitted fields are reset to their defaults, with the exception of password which is only changed when supplied. 


### Example

```csharp
using System;
using com.ultracart.admin.v2.Api;
using com.ultracart.admin.v2.Model;

namespace SdkSample.affiliate
{
    public class UpdateAffiliate
    {
        /*
         * updateAffiliate replaces an existing affiliate. This is a full replacement (PUT): any field you
         * omit is reset to its default, with the single exception of password, which is left unchanged when
         * not supplied. The safe pattern is therefore get -> modify -> update.
         *
         * To stay self-contained this sample first inserts an affiliate, then updates its company name.
         * This call changes data. Requires the affiliate_write permission.
         */
        public static void Execute()
        {
            Console.WriteLine("--- " + typeof(UpdateAffiliate).Name + " ---");

            try
            {
                AffiliateApi affiliateApi = new AffiliateApi(Constants.ApiKey);

                // Insert one so we have something to update.
                Affiliate newAffiliate = new Affiliate();
                newAffiliate.FirstName = "Update";
                newAffiliate.LastName = "Sample";
                newAffiliate.Email = "update.sample@example.com";
                newAffiliate.Status = Affiliate.StatusEnum.Active;

                AffiliateResponse insertResponse = affiliateApi.InsertAffiliate(newAffiliate, null, null);
                int affiliateOid = insertResponse.Affiliate.AffiliateOid;
                Console.WriteLine($"Inserted affiliate oid = {affiliateOid}");

                // Re-read it, change a field, and write the whole object back.
                Affiliate existing = affiliateApi.GetAffiliate(affiliateOid, null).Affiliate;
                existing.CompanyName = "Updated Company Name LLC";

                Affiliate updated = affiliateApi.UpdateAffiliate(affiliateOid, existing, null).Affiliate;
                Console.WriteLine($"Updated affiliate oid = {updated.AffiliateOid}");
                Console.WriteLine($"  Company is now: {updated.CompanyName}");
            }
            catch (Exception ex)
            {
                Console.WriteLine("Error: " + ex.Message);
                Console.WriteLine(ex.StackTrace);
            }
        }
    }
}
```


### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **affiliateOid** | **int**| The affiliate oid to update. | 
 **affiliate** | [**Affiliate**](Affiliate.md)| Affiliate to update | 
 **expand** | **string**| The object expansion to perform on the result.  See documentation for examples | [optional] 

### Return type

[**AffiliateResponse**](AffiliateResponse.md)

### Authorization

[ultraCartOauth](../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: application/json; charset=UTF-8
- **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful response |  -  |
| **400** | Status Code 400: bad request input such as invalid json |  * UC-REST-ERROR - Contains human readable error message <br>  |
| **401** | Status Code 401: invalid credentials supplied |  * UC-REST-ERROR - Contains human readable error message <br>  |
| **410** | Status Code 410: Your authorized application has been disabled by UltraCart |  * UC-REST-ERROR - Contains human readable error message <br>  |
| **429** | Status Code 429: you have exceeded the allowed API call rate limit for your application. |  * UC-REST-ERROR - Contains human readable error message <br>  |
| **500** | Status Code 500: any server side error.  the body will contain a generic server error message |  * UC-REST-ERROR - Contains human readable error message <br>  |

[[Back to top]](#)
[[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

