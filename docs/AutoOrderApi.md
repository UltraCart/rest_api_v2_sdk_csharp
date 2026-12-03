# com.ultracart.admin.v2.Api.AutoOrderApi

All URIs are relative to *https://secure.ultracart.com/rest/v2*

Method | HTTP request | Description
------------- | ------------- | -------------
[**AttemptAutoOrderRebill**](AutoOrderApi.md#attemptautoorderrebill) | **POST** /auto_order/auto_orders/{auto_order_oid}/rebill | Attempt a failed rebill on an auto order
[**CancelAutoOrderItemByReferenceOrderId**](AutoOrderApi.md#cancelautoorderitembyreferenceorderid) | **POST** /auto_order/auto_orders/reference_order_id/{reference_order_id}/items/original/{original_item_id}/cancel | Cancel a single item on an auto order
[**ConsolidateAutoOrders**](AutoOrderApi.md#consolidateautoorders) | **PUT** /auto_order/auto_orders/{auto_order_oid}/consolidate | Consolidates multiple auto orders
[**EstablishAutoOrderByReferenceOrderId**](AutoOrderApi.md#establishautoorderbyreferenceorderid) | **POST** /auto_order/auto_orders/reference_order_id/{reference_order_id} | Establish an auto order by referencing a regular order id
[**GetAutoOrder**](AutoOrderApi.md#getautoorder) | **GET** /auto_order/auto_orders/{auto_order_oid} | Retrieve an auto order by oid
[**GetAutoOrderByCode**](AutoOrderApi.md#getautoorderbycode) | **GET** /auto_order/auto_orders/code/{auto_order_code} | Retrieve an auto order by code
[**GetAutoOrderByReferenceOrderId**](AutoOrderApi.md#getautoorderbyreferenceorderid) | **GET** /auto_order/auto_orders/reference_order_id/{reference_order_id} | Retrieve an auto order by order id
[**GetAutoOrderCancelReasons**](AutoOrderApi.md#getautoordercancelreasons) | **GET** /auto_order/auto_orders/cancel_reasons | Retrieve auto order cancel reasons.
[**GetAutoOrderEmails**](AutoOrderApi.md#getautoorderemails) | **GET** /auto_order/auto_orders/{auto_order_oid}/emails | Retrieve email delivery information for this auto order.
[**GetAutoOrderUpdateBillingUrl**](AutoOrderApi.md#getautoorderupdatebillingurl) | **GET** /auto_order/auto_orders/{auto_order_oid}/update_billing_url | Generate an auto order update billing url
[**GetAutoOrders**](AutoOrderApi.md#getautoorders) | **GET** /auto_order/auto_orders | Retrieve auto orders
[**GetAutoOrdersBatch**](AutoOrderApi.md#getautoordersbatch) | **POST** /auto_order/auto_orders/batch | Retrieve auto order batch
[**GetAutoOrdersByQuery**](AutoOrderApi.md#getautoordersbyquery) | **POST** /auto_order/auto_orders/query | Retrieve auto orders by query
[**PauseAutoOrder**](AutoOrderApi.md#pauseautoorder) | **PUT** /auto_order/auto_orders/{auto_order_oid}/pause | Pause auto order
[**UpdateAutoOrder**](AutoOrderApi.md#updateautoorder) | **PUT** /auto_order/auto_orders/{auto_order_oid} | Update an auto order
[**UpdateAutoOrderItemAddOns**](AutoOrderApi.md#updateautoorderitemaddons) | **PUT** /auto_order/auto_orders/{auto_order_oid}/items/{auto_order_item_oid}/add_ons | Update an auto order item add ons
[**UpdateAutoOrderItemFrequency**](AutoOrderApi.md#updateautoorderitemfrequency) | **PUT** /auto_order/auto_orders/{auto_order_oid}/items/{auto_order_item_oid}/frequency | Update an auto order item frequency
[**UpdateAutoOrderItemProperties**](AutoOrderApi.md#updateautoorderitemproperties) | **PUT** /auto_order/auto_orders/{auto_order_oid}/items/{auto_order_item_oid}/properties | Update an auto order item properties
[**UpdateAutoOrderPayment**](AutoOrderApi.md#updateautoorderpayment) | **PUT** /auto_order/auto_orders/{auto_order_oid}/payment | Update the payment information on an auto order
[**UpdateAutoOrderProperties**](AutoOrderApi.md#updateautoorderproperties) | **PUT** /auto_order/auto_orders/{auto_order_oid}/properties | Update an auto order properties
[**UpdateAutoOrdersBatch**](AutoOrderApi.md#updateautoordersbatch) | **PUT** /auto_order/auto_orders/batch | Update multiple auto orders



## AttemptAutoOrderRebill

> AutoOrderRebillResponse AttemptAutoOrderRebill (int autoOrderOid, string expand = null)

Attempt a failed rebill on an auto order

Attempts to rebill an auto order using the payment information already on the original order.  The attempt is refused if the auto order is scheduled to charge within the next five minutes, or if it was already billed within the last 24 hours, both of which guard against double charging.  Runs synchronously and may take some time while the gateway is contacted.  A declined card is reported in the response body rather than as an API error. 


### Example

```csharp
using com.ultracart.admin.v2.Api;
using com.ultracart.admin.v2.Model;

namespace SdkSample.auto_order
{
    public class AttemptAutoOrderRebill
    {
        /*
         * attemptAutoOrderRebill attempts to rebill an auto order right now, using the payment information already
         * on the original order.  This is typically used after a rebill failed (for example a declined card) and the
         * customer has since resolved the problem.
         *
         * WARNING: this charges the customer.  It creates a rebill order when the charge succeeds.
         *
         * The attempt is refused if the auto order is scheduled to charge within the next five minutes, or if it was
         * already billed within the last 24 hours.  Both rules guard against double charging.
         * The call runs synchronously and may take some time while the payment gateway is contacted.
         * A declined card is NOT an API error.  Check rebill_attempted, rebill_success, rebill_order_id and
         * failure_reason on the response to learn what happened.
         *
         * If the card needs to be replaced first, see updateAutoOrderPayment (which can also attempt the rebill).
         */
        public static void Execute()
        {
            AutoOrderApi autoOrderApi = new AutoOrderApi(Constants.ApiKey);

            string expand = "items"; // see https://www.ultracart.com/api/#resource_auto_order.html for list
            int autoOrderOid = 8864708; // use getAutoOrdersByQuery or getAutoOrder to find the auto_order_oid

            AutoOrderRebillResponse apiResponse = autoOrderApi.AttemptAutoOrderRebill(autoOrderOid, expand);

            System.Console.WriteLine("Rebill attempted: " + apiResponse.RebillAttempted);
            System.Console.WriteLine("Rebill success: " + apiResponse.RebillSuccess);
            if (apiResponse.RebillSuccess == true)
            {
                System.Console.WriteLine("Rebill order id: " + apiResponse.RebillOrderId);
            }
            else
            {
                System.Console.WriteLine("Failure reason: " + apiResponse.FailureReason);
            }
            System.Console.WriteLine(apiResponse.AutoOrder);
        }
    }
}
```


### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **autoOrderOid** | **int**| The auto order oid to rebill. | 
 **expand** | **string**| The object expansion to perform on the result.  See documentation for examples | [optional] 

### Return type

[**AutoOrderRebillResponse**](AutoOrderRebillResponse.md)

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


## CancelAutoOrderItemByReferenceOrderId

> AutoOrderResponse CancelAutoOrderItemByReferenceOrderId (string referenceOrderId, string originalItemId, string expand = null, AutoOrderItemCancelRequest autoOrderItemCancelRequest = null)

Cancel a single item on an auto order

Cancels a single item on an auto order identified by the original order id and the item's original_item_id.  The request body may specify mode=end (soft cancel by setting no_order_after_dts to the current time, preserving the row for reporting; this is the default when the body is omitted) or mode=remove (hard delete).  Returns the updated auto order based upon expansion. 


### Example

```csharp
using System;
using System.Reflection;
using com.ultracart.admin.v2.Api;
using com.ultracart.admin.v2.Model;

// NOTE: requires com.ultracart.admin.v2 version that ships CancelAutoOrderItemByReferenceOrderId.
// At the time this sample was written NuGet only had 4.1.66; a newer publish is required.
namespace SdkSample.auto_order
{
    public class CancelAutoOrderItemByReferenceOrderId
    {
        /*
         * Cancel a single item on an auto order, identified by the reference (original) order id
         * that placed the auto order and the original item id on that order. This is useful when
         * you know the original UltraCart order id rather than the auto_order_oid.
         */
        public static void Execute()
        {
            Console.WriteLine("--- " + MethodBase.GetCurrentMethod()?.DeclaringType?.Name + " ---");

            try
            {
                AutoOrderApi autoOrderApi = new AutoOrderApi(Constants.ApiKey);

                string referenceOrderId = "DEMO-12345678"; // the UltraCart order id that placed the auto order
                string originalItemId   = "ITEM001";       // the merchant item id on that original order
                string expand           = "items";         // see https://www.ultracart.com/api/#resource_auto_order.html for list

                AutoOrderResponse response = autoOrderApi.CancelAutoOrderItemByReferenceOrderId(
                    referenceOrderId,
                    originalItemId,
                    expand
                );
                AutoOrder autoOrder = response.AutoOrder;
                Console.WriteLine(autoOrder);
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
 **referenceOrderId** | **string**| The reference order id (original_order_id) of the auto order. | 
 **originalItemId** | **string**| The original_item_id (SKU) of the item to cancel. | 
 **expand** | **string**| The object expansion to perform on the result.  See documentation for examples | [optional] 
 **autoOrderItemCancelRequest** | [**AutoOrderItemCancelRequest**](AutoOrderItemCancelRequest.md)| Cancel request.  Body is optional; omit for default mode&#x3D;end. | [optional] 

### Return type

[**AutoOrderResponse**](AutoOrderResponse.md)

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


## ConsolidateAutoOrders

> AutoOrderResponse ConsolidateAutoOrders (int autoOrderOid, AutoOrderConsolidate autoOrderConsolidate, string expand = null)

Consolidates multiple auto orders

Consolidates mutliple auto orders on the UltraCart account. 


### Example

```csharp
using System;
using System.Collections.Generic;
using System.Reflection;
using com.ultracart.admin.v2.Api;
using com.ultracart.admin.v2.Model;

namespace SdkSample.auto_order
{
    public class ConsolidateAutoOrders
    {
        /*
         *
         * consolidateAutoOrders
         * an auto order with no items, the original_order is used for shipping, billing, and payment information.
         * Once you have your empty auto order, add items to it and call updateAutoOrder.
         *
         */
        public static void Execute()
        {
            Console.WriteLine("--- " + MethodBase.GetCurrentMethod()?.DeclaringType?.Name + " ---");
            
            try
            {
                // Create auto order API instance using API key
                AutoOrderApi autoOrderApi = new AutoOrderApi(Constants.ApiKey);
                
                string expand = "items,items.future_schedules,original_order,rebill_orders"; // see https://www.ultracart.com/api/#resource_auto_order.html for list
                
                int targetAutoOrderOid = 123456789; // set getAutoOrdersByQuery for retrieving auto orders where you can get their auto_order_oid.
                AutoOrderConsolidate consolidateRequest = new AutoOrderConsolidate();
                consolidateRequest.SourceAutoOrderOids = new List<int> { 23456789, 3456789 }; // these are the autoorder_oids you wish to consolidate into the target.
                
                var apiResponse = autoOrderApi.ConsolidateAutoOrders(targetAutoOrderOid, consolidateRequest, expand);
                
                var consolidatedAutoOrder = apiResponse.AutoOrder;
                
                // TODO: make sure the consolidated order has all the items and history of all orders.
                Console.WriteLine(consolidatedAutoOrder);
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
 **autoOrderOid** | **int**| The auto order oid to consolidate into. | 
 **autoOrderConsolidate** | [**AutoOrderConsolidate**](AutoOrderConsolidate.md)| Auto orders to consolidate | 
 **expand** | **string**| The object expansion to perform on the result.  See documentation for examples | [optional] 

### Return type

[**AutoOrderResponse**](AutoOrderResponse.md)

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


## EstablishAutoOrderByReferenceOrderId

> AutoOrderResponse EstablishAutoOrderByReferenceOrderId (string referenceOrderId, string expand = null)

Establish an auto order by referencing a regular order id

Establish an auto order by referencing a regular order id.  The result will be an auto order without any items.  You should add the items and perform an update call.  Orders must be less than 60 days old and use a credit card payment. 


### Example

```csharp
using System;
using System.Collections.Generic;
using System.Reflection;
using com.ultracart.admin.v2.Api;
using com.ultracart.admin.v2.Model;

namespace SdkSample.auto_order
{
    public class EstablishAutoOrderByReferenceOrderId
    {
        /*
         *
         * This method takes a normal order id and creates an empty auto order from it.  While this might seem useless having
         * an auto order with no items, the original_order is used for shipping, billing, and payment information.
         * Once you have your empty auto order, add items to it and call updateAutoOrder.
         *
         */
        public static void Execute()
        {
            Console.WriteLine("--- " + MethodBase.GetCurrentMethod()?.DeclaringType?.Name + " ---");
            
            try
            {
                // Create auto order API instance using API key
                AutoOrderApi autoOrderApi = new AutoOrderApi(Constants.ApiKey);
                
                string expand = "items,items.future_schedules,original_order,rebill_orders"; // see https://www.ultracart.com/api/#resource_auto_order.html for list
                
                string originalOrderId = "DEMO-123457";
                var apiResponse = autoOrderApi.EstablishAutoOrderByReferenceOrderId(originalOrderId, expand);
                
                AutoOrder emptyAutoOrder = apiResponse.AutoOrder;
                int autoOrderOid = emptyAutoOrder.AutoOrderOid;
                
                List<AutoOrderItem> items = new List<AutoOrderItem>();
                AutoOrderItem item = new AutoOrderItem();
                item.OriginalItemId = "ITEM_ABC"; // This item should be configured with auto order features.
                item.OriginalQuantity = 1;
                item.ArbitraryUnitCost = 59.99m;
                // Valid Frequencies
                // "Weekly", "Biweekly", "Every...", "Every 10 Days", "Every 4 Weeks", "Every 6 Weeks", "Every 8 Weeks", "Every 24 Days", "Every 28 Days", "Monthly",
                // "Every 45 Days", "Every 2 Months", "Every 3 Months", "Every 4 Months", "Every 5 Months", "Every 6 Months", "Yearly"
                item.Frequency = AutoOrderItem.FrequencyEnum.Monthly;
                items.Add(item);
                emptyAutoOrder.Items = items;
                
                string validateOriginalOrder = "No";
                var updateResponse = autoOrderApi.UpdateAutoOrder(autoOrderOid, emptyAutoOrder, validateOriginalOrder, expand);
                AutoOrder updatedAutoOrder = updateResponse.AutoOrder;
                Console.WriteLine(updatedAutoOrder);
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
 **referenceOrderId** | **string**| The order id to attach this auto order to | 
 **expand** | **string**| The object expansion to perform on the result.  See documentation for examples | [optional] 

### Return type

[**AutoOrderResponse**](AutoOrderResponse.md)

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


## GetAutoOrder

> AutoOrderResponse GetAutoOrder (int autoOrderOid, string expand = null)

Retrieve an auto order by oid

Retrieves a single auto order using the specified auto order oid. 


### Example

```csharp
using System;
using System.Reflection;
using com.ultracart.admin.v2.Api;
using com.ultracart.admin.v2.Model;

namespace SdkSample.auto_order
{
    public class GetAutoOrder
    {
        /*
         * retrieves an auto_order given the auto_order_oid;
         */
        public static void Execute()
        {
            Console.WriteLine("--- " + MethodBase.GetCurrentMethod()?.DeclaringType?.Name + " ---");
            
            try
            {
                // Create auto order API instance using API key
                AutoOrderApi autoOrderApi = new AutoOrderApi(Constants.ApiKey);
                
                string expand = "items,items.future_schedules,original_order,rebill_orders"; // see https://www.ultracart.com/api/#resource_auto_order.html for list
                int autoOrderOid = 123456789; // If you don't know the oid, use getAutoOrdersByQuery for retrieving auto orders
                
                var apiResponse = autoOrderApi.GetAutoOrder(autoOrderOid, expand);
                AutoOrder autoOrder = apiResponse.AutoOrder;
                
                Console.WriteLine(autoOrder);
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
 **autoOrderOid** | **int**| The auto order oid to retrieve. | 
 **expand** | **string**| The object expansion to perform on the result.  See documentation for examples | [optional] 

### Return type

[**AutoOrderResponse**](AutoOrderResponse.md)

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


## GetAutoOrderByCode

> AutoOrderResponse GetAutoOrderByCode (string autoOrderCode, string expand = null)

Retrieve an auto order by code

Retrieves a single auto order using the specified reference (original) order id. 


### Example

```csharp
using System;
using System.Reflection;
using com.ultracart.admin.v2.Api;
using com.ultracart.admin.v2.Model;

namespace SdkSample.auto_order
{
    public class GetAutoOrderByCode
    {
        /*
         * This example illustrates how to query an auto order when you know the 'code'.  Each AutoOrder has a unique
         * identifier used by UltraCart called an OID (Object Identifier).  AutoOrders also have a unique code which
         * is (arguably) an easy way for customers to discuss a specific auto order with a merchant.
         * The codes look like this: "RT2A9CBSX9"
         *
         * It is doubtful that an UltraCart merchant will ever make use of this method.
         *
         * These are the possible expansion values for auto orders.  This list is taken from www.ultracart.com/api/
         * and may become stale. Please review the master website when in doubt.
         * items
         * items.future_schedules
         * items.sample_schedule
         * original_order
         * original_order.affiliate
         * original_order.affiliate.ledger
         * original_order.auto_order
         * original_order.billing
         * original_order.buysafe
         * original_order.channel_partner
         * original_order.checkout
         * original_order.coupon
         * original_order.customer_profile
         * original_order.digital_order
         * original_order.edi
         * original_order.fraud_score
         * original_order.gift
         * original_order.gift_certificate
         * original_order.internal
         * original_order.item
         * original_order.linked_shipment
         * original_order.marketing
         * original_order.payment
         * original_order.payment.transaction
         * original_order.quote
         * original_order.salesforce
         * original_order.shipping
         * original_order.summary
         * original_order.taxes
         * rebill_orders
         * rebill_orders.affiliate
         * rebill_orders.affiliate.ledger
         * rebill_orders.auto_order
         * rebill_orders.billing
         * rebill_orders.buysafe
         * rebill_orders.channel_partner
         * rebill_orders.checkout
         * rebill_orders.coupon
         * rebill_orders.customer_profile
         * rebill_orders.digital_order
         * rebill_orders.edi
         * rebill_orders.fraud_score
         * rebill_orders.gift
         * rebill_orders.gift_certificate
         * rebill_orders.internal
         * rebill_orders.item
         * rebill_orders.linked_shipment
         * rebill_orders.marketing
         * rebill_orders.payment
         * rebill_orders.payment.transaction
         * rebill_orders.quote
         * rebill_orders.salesforce
         * rebill_orders.shipping
         * rebill_orders.summary
         * rebill_orders.taxes
         */
        public static void Execute()
        {
            Console.WriteLine("--- " + MethodBase.GetCurrentMethod()?.DeclaringType?.Name + " ---");
            
            try
            {
                // Create auto order API instance using API key
                AutoOrderApi autoOrderApi = new AutoOrderApi(Constants.ApiKey);
                
                string expand = "items,items.future_schedules,original_order,rebill_orders"; // contact us if you're unsure what you need
                string code = "RT2A9CBSX9";
                var apiResponse = autoOrderApi.GetAutoOrderByCode(code, expand);
                AutoOrder autoOrder = apiResponse.AutoOrder;
                
                // this will be verbose...
                Console.WriteLine(autoOrder);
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
 **autoOrderCode** | **string**| The auto order oid to retrieve. | 
 **expand** | **string**| The object expansion to perform on the result.  See documentation for examples | [optional] 

### Return type

[**AutoOrderResponse**](AutoOrderResponse.md)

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


## GetAutoOrderByReferenceOrderId

> AutoOrderResponse GetAutoOrderByReferenceOrderId (string referenceOrderId, string expand = null)

Retrieve an auto order by order id

Retrieves a single auto order using the specified reference (original) order id. 


### Example

```csharp
using System;
using System.Reflection;
using com.ultracart.admin.v2.Api;
using com.ultracart.admin.v2.Model;

namespace SdkSample.auto_order
{
    public class GetAutoOrderByReferenceOrderId
    {
        /*
         * This example illustrates how to query an auto order when you know the original order id.
         * These are the possible expansion values for auto orders.  This list is taken from www.ultracart.com/api/
         * and may become stale. Please review the master website when in doubt.
         * items
         * items.future_schedules
         * items.sample_schedule
         * original_order
         * original_order.affiliate
         * original_order.affiliate.ledger
         * original_order.auto_order
         * original_order.billing
         * original_order.buysafe
         * original_order.channel_partner
         * original_order.checkout
         * original_order.coupon
         * original_order.customer_profile
         * original_order.digital_order
         * original_order.edi
         * original_order.fraud_score
         * original_order.gift
         * original_order.gift_certificate
         * original_order.internal
         * original_order.item
         * original_order.linked_shipment
         * original_order.marketing
         * original_order.payment
         * original_order.payment.transaction
         * original_order.quote
         * original_order.salesforce
         * original_order.shipping
         * original_order.summary
         * original_order.taxes
         * rebill_orders
         * rebill_orders.affiliate
         * rebill_orders.affiliate.ledger
         * rebill_orders.auto_order
         * rebill_orders.billing
         * rebill_orders.buysafe
         * rebill_orders.channel_partner
         * rebill_orders.checkout
         * rebill_orders.coupon
         * rebill_orders.customer_profile
         * rebill_orders.digital_order
         * rebill_orders.edi
         * rebill_orders.fraud_score
         * rebill_orders.gift
         * rebill_orders.gift_certificate
         * rebill_orders.internal
         * rebill_orders.item
         * rebill_orders.linked_shipment
         * rebill_orders.marketing
         * rebill_orders.payment
         * rebill_orders.payment.transaction
         * rebill_orders.quote
         * rebill_orders.salesforce
         * rebill_orders.shipping
         * rebill_orders.summary
         * rebill_orders.taxes
         */
        public static void Execute()
        {
            Console.WriteLine("--- " + MethodBase.GetCurrentMethod()?.DeclaringType?.Name + " ---");

            try
            {
                // Create auto order API instance using API key
                AutoOrderApi autoOrderApi = new AutoOrderApi(Constants.ApiKey);

                string expand =
                    "items,items.future_schedules,original_order,rebill_orders"; // contact us if you're unsure what you need
                string originalOrderId = "DEMO-12345678";
                var apiResponse = autoOrderApi.GetAutoOrderByReferenceOrderId(originalOrderId, expand);
                AutoOrder autoOrder = apiResponse.AutoOrder;

                // this will be verbose...
                Console.WriteLine(autoOrder);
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
 **referenceOrderId** | **string**| The auto order oid to retrieve. | 
 **expand** | **string**| The object expansion to perform on the result.  See documentation for examples | [optional] 

### Return type

[**AutoOrderResponse**](AutoOrderResponse.md)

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


## GetAutoOrderCancelReasons

> AutoOrderCancelReasonsResponse GetAutoOrderCancelReasons ()

Retrieve auto order cancel reasons.

Retrieves auto order cancel reasons. 


### Example

```csharp
using System;
using System.Reflection;
using com.ultracart.admin.v2.Api;
using com.ultracart.admin.v2.Model;

namespace SdkSample.auto_order
{
    public class GetAutoOrderCancelReasons
    {
        /*
         * Retrieves the list of cancel reasons that can be presented to customers when
         * cancelling an auto order (e.g., in MyAccount). Each reason includes the reason
         * text, an optional MyAccount alternate description, and whether the reason is
         * visible in MyAccount.
         */
        public static void Execute()
        {
            Console.WriteLine("--- " + MethodBase.GetCurrentMethod()?.DeclaringType?.Name + " ---");

            try
            {
                AutoOrderApi autoOrderApi = new AutoOrderApi(Constants.ApiKey);

                AutoOrderCancelReasonsResponse response = autoOrderApi.GetAutoOrderCancelReasons();

                foreach (AutoOrderCancelReason cancelReason in response.CancelReasons)
                {
                    Console.WriteLine(cancelReason);
                }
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

[**AutoOrderCancelReasonsResponse**](AutoOrderCancelReasonsResponse.md)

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


## GetAutoOrderEmails

> AutoOrderEmailsResponse GetAutoOrderEmails (int autoOrderOid)

Retrieve email delivery information for this auto order.

Retrieves email delivery records associated with the specified auto order. 


### Example

```csharp
using System.Collections.Generic;
using com.ultracart.admin.v2.Api;
using com.ultracart.admin.v2.Model;

namespace SdkSample.auto_order
{
    public class GetAutoOrderEmails
    {
        /*
         * getAutoOrderEmails retrieves the email delivery records associated with an auto order.
         * Each record describes one email sent for the auto order: the recipient, subject, send date and
         * delivery details (delivered, opened, clicked, bounced or skipped, with the reason when available).
         *
         * This call is read-only.
         *
         * auto_order_oid: the unique identifier of the auto order.  Use getAutoOrdersByQuery or getAutoOrder to find it.
         */
        public static void Execute()
        {
            AutoOrderApi autoOrderApi = new AutoOrderApi(Constants.ApiKey);

            int autoOrderOid = 8516476; // use getAutoOrdersByQuery or getAutoOrder to find the auto_order_oid

            AutoOrderEmailsResponse apiResponse = autoOrderApi.GetAutoOrderEmails(autoOrderOid);
            List<AutoOrderEmail> emails = apiResponse.Emails;

            foreach (AutoOrderEmail email in emails)
            {
                System.Console.WriteLine(email);
            }
        }
    }
}
```


### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **autoOrderOid** | **int**| The auto order oid to retrieve email delivery information for. | 

### Return type

[**AutoOrderEmailsResponse**](AutoOrderEmailsResponse.md)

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


## GetAutoOrderUpdateBillingUrl

> OrderAutoOrderUpdateBillingUrlResponse GetAutoOrderUpdateBillingUrl (int autoOrderOid)

Generate an auto order update billing url

Generates the url a customer can use to update the billing information on this auto order.  This is the same url sent in the auto order update billing email. 


### Example

```csharp
using System;
using System.Reflection;
using com.ultracart.admin.v2.Api;
using com.ultracart.admin.v2.Model;

namespace SdkSample.auto_order
{
    public class GetAutoOrderUpdateBillingUrl
    {
        /*
         * AutoOrderApi.getAutoOrderUpdateBillingUrl() generates the url a customer can use to update the billing
         * information on an auto order.  This is the same url sent in the auto order update billing email.
         * Requires the auto_order_write scope, because the url carries a customer access token.
         */
        public static void Execute()
        {
            Console.WriteLine("--- " + MethodBase.GetCurrentMethod()?.DeclaringType?.Name + " ---");

            try
            {
                // Create auto order API instance using API key
                AutoOrderApi autoOrderApi = new AutoOrderApi(Constants.ApiKey);

                int autoOrderOid = 123456789; // If you don't know the oid, use getAutoOrdersByQuery for retrieving auto orders

                OrderAutoOrderUpdateBillingUrlResponse apiResponse = autoOrderApi.GetAutoOrderUpdateBillingUrl(autoOrderOid);

                // WARNING: the update billing url grants access to the customer's billing information.
                // Do not log it or expose it publicly in production.  Deliver it only to the customer.
                Console.WriteLine("Update billing url: " + apiResponse.UpdateBillingUrl);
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
 **autoOrderOid** | **int**| The auto order oid to generate the update billing url for. | 

### Return type

[**OrderAutoOrderUpdateBillingUrlResponse**](OrderAutoOrderUpdateBillingUrlResponse.md)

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


## GetAutoOrders

> AutoOrdersResponse GetAutoOrders (string autoOrderCode = null, string originalOrderId = null, string firstName = null, string lastName = null, string company = null, string city = null, string state = null, string postalCode = null, string countryCode = null, string phone = null, string email = null, string originalOrderDateBegin = null, string originalOrderDateEnd = null, string nextShipmentDateBegin = null, string nextShipmentDateEnd = null, string cardType = null, string itemId = null, string status = null, int? limit = null, int? offset = null, string since = null, string sort = null, string expand = null)

Retrieve auto orders

Retrieves auto orders from the account.  If no parameters are specified, all auto orders will be returned.  You will need to make multiple API calls in order to retrieve the entire result set since this API performs result set pagination. 


### Example

```csharp
using System;
using System.Collections.Generic;
using System.Reflection;
using com.ultracart.admin.v2.Api;
using com.ultracart.admin.v2.Model;

namespace SdkSample.auto_order
{
    public class GetAutoOrders
    {
        /*
        getAutoOrders provides a query service on AutoOrders (aka subscriptions or recurring orders) within the UltraCart
        system. It was the first query provided and the most cumbersome to use.  Please use getAutoOrdersByQuery for an
        easier query method.  If you have multiple auto_order_oids and need the corresponding objects, consider
        getAutoOrdersBatch() to reduce call count.
        */
        public static void Execute()
        {
            Console.WriteLine("--- " + MethodBase.GetCurrentMethod()?.DeclaringType?.Name + " ---");
            
            try
            {
                List<AutoOrder> autoOrders = new List<AutoOrder>();
                
                int iteration = 1;
                int offset = 0;
                int limit = 200;
                bool moreRecordsToFetch = true;
                
                // Create auto order API instance using API key
                AutoOrderApi autoOrderApi = new AutoOrderApi(Constants.ApiKey);
                
                while (moreRecordsToFetch)
                {
                    Console.WriteLine($"executing iteration {iteration}");
                    List<AutoOrder> chunkOfAutoOrders = GetAutoOrderChunk(autoOrderApi, offset, limit);
                    autoOrders.AddRange(chunkOfAutoOrders);
                    offset = offset + limit;
                    moreRecordsToFetch = chunkOfAutoOrders.Count == limit;
                    iteration++;
                }
                
                // Display the auto orders
                foreach (var autoOrder in autoOrders)
                {
                    Console.WriteLine(autoOrder);
                }
                
                Console.WriteLine($"Total auto orders retrieved: {autoOrders.Count}");
            }
            catch (Exception ex)
            {
                Console.WriteLine($"Error: {ex.Message}");
                Console.WriteLine(ex.StackTrace);
            }
        }
        
        /// <summary>
        /// Returns a chunk of auto orders based on query parameters
        /// </summary>
        /// <param name="autoOrderApi">The auto order API instance</param>
        /// <param name="offset">Pagination offset</param>
        /// <param name="limit">Maximum number of records to return</param>
        /// <returns>List of matching auto orders</returns>
        public static List<AutoOrder> GetAutoOrderChunk(AutoOrderApi autoOrderApi, int offset, int limit)
        {
            string expand = "items,original_order,rebill_orders";
            // see www.ultracart.com/api/ for all the expansion fields available (this list below may become stale)
            /*
            Possible Order Expansions:

            add_ons                             items.sample_schedule	        original_order.buysafe	        original_order.payment.transaction
            items	                            original_order	                original_order.channel_partner	original_order.quote
            items.future_schedules	            original_order.affiliate	    original_order.checkout	        original_order.salesforce
            original_order.affiliate.ledger	    original_order.coupon	        original_order.shipping
            original_order.auto_order	        original_order.customer_profile	original_order.summary
            original_order.billing	            original_order.digital_order	original_order.taxes
            rebill_orders	                    original_order.edi	            rebill_orders.affiliate
            rebill_orders.affiliate.ledger	    original_order.fraud_score	    rebill_orders.auto_order
            rebill_orders.billing	            original_order.gift	            rebill_orders.buysafe
            rebill_orders.channel_partner	    original_order.gift_certificate	rebill_orders.checkout
            rebill_orders.coupon	            original_order.internal	        rebill_orders.customer_profile
            rebill_orders.digital_order	        original_order.item	            rebill_orders.edi
            rebill_orders.fraud_score	        original_order.linked_shipment	rebill_orders.gift
            rebill_orders.gift_certificate      original_order.marketing	    rebill_orders.internal
            rebill_orders.item	                original_order.payment	        rebill_orders.linked_shipment
            rebill_orders.marketing	            rebill_orders.payment	        rebill_orders.quote
            rebill_orders.payment.transaction	rebill_orders.salesforce	    rebill_orders.shipping
            rebill_orders.summary	            rebill_orders.taxes
            */
            
            string autoOrderCode = null;
            string originalOrderId = null;
            string firstName = null;
            string lastName = null;
            string company = null;
            string city = null;
            string state = null;
            string postalCode = null;
            string countryCode = null;
            string phone = null;
            string email = "test@ultracart.com"; // <-- for this example, we are only filtering on email address.
            string originalOrderDateBegin = null;
            string originalOrderDateEnd = null;
            string nextShipmentDateBegin = null;
            string nextShipmentDateEnd = null;
            string cardType = null;
            string itemId = null;
            string status = null;
            string since = null;
            string sort = null;
            
            // see all these parameters?  that is why you should use getAutoOrdersByQuery() instead of getAutoOrders()
            var apiResponse = autoOrderApi.GetAutoOrders(autoOrderCode, originalOrderId, firstName, lastName,
                company, city, state, postalCode, countryCode, phone, email, originalOrderDateBegin,
                originalOrderDateEnd, nextShipmentDateBegin, nextShipmentDateEnd, cardType, itemId, status,
                limit, offset, since, sort, expand);
                
            if (apiResponse.AutoOrders != null)
            {
                return apiResponse.AutoOrders;
            }
            return new List<AutoOrder>();
        }
    }
}
```


### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **autoOrderCode** | **string**| Auto order code | [optional] 
 **originalOrderId** | **string**| Original order id | [optional] 
 **firstName** | **string**| First name | [optional] 
 **lastName** | **string**| Last name | [optional] 
 **company** | **string**| Company | [optional] 
 **city** | **string**| City | [optional] 
 **state** | **string**| State | [optional] 
 **postalCode** | **string**| Postal code | [optional] 
 **countryCode** | **string**| Country code (ISO-3166 two letter) | [optional] 
 **phone** | **string**| Phone | [optional] 
 **email** | **string**| Email | [optional] 
 **originalOrderDateBegin** | **string**| Original order date begin | [optional] 
 **originalOrderDateEnd** | **string**| Original order date end | [optional] 
 **nextShipmentDateBegin** | **string**| Next shipment date begin | [optional] 
 **nextShipmentDateEnd** | **string**| Next shipment date end | [optional] 
 **cardType** | **string**| Card type | [optional] 
 **itemId** | **string**| Item ID | [optional] 
 **status** | **string**| Status | [optional] 
 **limit** | **int?**| The maximum number of records to return on this one API call. (Max 200) | [optional] [default to 100]
 **offset** | **int?**| Pagination of the record set.  Offset is a zero based index. | [optional] [default to 0]
 **since** | **string**| Fetch auto orders that have been created/modified since this date/time. | [optional] 
 **sort** | **string**| The sort order of the auto orders.  See Sorting documentation for examples of using multiple values and sorting by ascending and descending. | [optional] 
 **expand** | **string**| The object expansion to perform on the result.  See documentation for examples | [optional] 

### Return type

[**AutoOrdersResponse**](AutoOrdersResponse.md)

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


## GetAutoOrdersBatch

> AutoOrdersResponse GetAutoOrdersBatch (AutoOrderQueryBatch autoOrderBatch, string expand = null)

Retrieve auto order batch

Retrieves a group of auto orders from the account based on an array of auto order oids.  If more than 200 auto order ids are specified, the API call will fail with a bad request error. 


### Example

```csharp
using System;
using System.Collections.Generic;
using System.Reflection;
using com.ultracart.admin.v2.Api;
using com.ultracart.admin.v2.Model;

namespace SdkSample.auto_order
{
    public class GetAutoOrdersBatch
    {
        /*
         * This example illustrates how to retrieve auto orders when you have a list of auto_order_oid.
         * These are the possible expansion values for auto orders.  This list is taken from www.ultracart.com/api/
         * and may become stale. Please review the master website when in doubt.
         * items
         * items.future_schedules
         * items.sample_schedule
         * original_order
         * original_order.affiliate
         * original_order.affiliate.ledger
         * original_order.auto_order
         * original_order.billing
         * original_order.buysafe
         * original_order.channel_partner
         * original_order.checkout
         * original_order.coupon
         * original_order.customer_profile
         * original_order.digital_order
         * original_order.edi
         * original_order.fraud_score
         * original_order.gift
         * original_order.gift_certificate
         * original_order.internal
         * original_order.item
         * original_order.linked_shipment
         * original_order.marketing
         * original_order.payment
         * original_order.payment.transaction
         * original_order.quote
         * original_order.salesforce
         * original_order.shipping
         * original_order.summary
         * original_order.taxes
         * rebill_orders
         * rebill_orders.affiliate
         * rebill_orders.affiliate.ledger
         * rebill_orders.auto_order
         * rebill_orders.billing
         * rebill_orders.buysafe
         * rebill_orders.channel_partner
         * rebill_orders.checkout
         * rebill_orders.coupon
         * rebill_orders.customer_profile
         * rebill_orders.digital_order
         * rebill_orders.edi
         * rebill_orders.fraud_score
         * rebill_orders.gift
         * rebill_orders.gift_certificate
         * rebill_orders.internal
         * rebill_orders.item
         * rebill_orders.linked_shipment
         * rebill_orders.marketing
         * rebill_orders.payment
         * rebill_orders.payment.transaction
         * rebill_orders.quote
         * rebill_orders.salesforce
         * rebill_orders.shipping
         * rebill_orders.summary
         * rebill_orders.taxes*
         */
        public static void Execute()
        {
            Console.WriteLine("--- " + MethodBase.GetCurrentMethod()?.DeclaringType?.Name + " ---");

            try
            {
                // Create auto order API instance using API key
                AutoOrderApi autoOrderApi = new AutoOrderApi(Constants.ApiKey);

                string expand =
                    "items,items.future_schedules,original_order,rebill_orders"; // contact us if you're unsure what you need
                List<int> autoOrderOids = new List<int> { 123456, 234567, 345678, 456789 };

                AutoOrderQueryBatch batchRequest = new AutoOrderQueryBatch();
                batchRequest.AutoOrderOids = autoOrderOids;

                var apiResponse = autoOrderApi.GetAutoOrdersBatch(batchRequest, expand);
                List<AutoOrder> autoOrders = apiResponse.AutoOrders;

                // Display auto orders
                foreach (var autoOrder in autoOrders)
                {
                    Console.WriteLine(autoOrder);
                }

                Console.WriteLine($"Retrieved {autoOrders.Count} auto orders");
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
 **autoOrderBatch** | [**AutoOrderQueryBatch**](AutoOrderQueryBatch.md)| Auto order batch | 
 **expand** | **string**| The object expansion to perform on the result. | [optional] 

### Return type

[**AutoOrdersResponse**](AutoOrdersResponse.md)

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


## GetAutoOrdersByQuery

> AutoOrdersResponse GetAutoOrdersByQuery (AutoOrderQuery autoOrderQuery, int? limit = null, int? offset = null, string sort = null, string expand = null)

Retrieve auto orders by query

Retrieves a group of auto orders from the account based on a query object.  You will need to make multiple API calls in order to retrieve the entire result set since this API performs result set pagination. 


### Example

```csharp
using System;
using System.Collections.Generic;
using System.Reflection;
using com.ultracart.admin.v2.Api;
using com.ultracart.admin.v2.Model;

namespace SdkSample.auto_order
{
    public class GetAutoOrdersByQuery
    {
        /*
         * This example illustrates how to retrieve auto orders and handle pagination.
         *
             * These are the possible expansion values for auto orders.  This list is taken from www.ultracart.com/api/
             * and may become stale. Please review the master website when in doubt.
            items
            items.future_schedules
            items.sample_schedule
            original_order
            original_order.affiliate
            original_order.affiliate.ledger
            original_order.auto_order
            original_order.billing
            original_order.buysafe
            original_order.channel_partner
            original_order.checkout
            original_order.coupon
            original_order.customer_profile
            original_order.digital_order
            original_order.edi
            original_order.fraud_score
            original_order.gift
            original_order.gift_certificate
            original_order.internal
            original_order.item
            original_order.linked_shipment
            original_order.marketing
            original_order.payment
            original_order.payment.transaction
            original_order.quote
            original_order.salesforce
            original_order.shipping
            original_order.summary
            original_order.taxes
            rebill_orders
            rebill_orders.affiliate
            rebill_orders.affiliate.ledger
            rebill_orders.auto_order
            rebill_orders.billing
            rebill_orders.buysafe
            rebill_orders.channel_partner
            rebill_orders.checkout
            rebill_orders.coupon
            rebill_orders.customer_profile
            rebill_orders.digital_order
            rebill_orders.edi
            rebill_orders.fraud_score
            rebill_orders.gift
            rebill_orders.gift_certificate
            rebill_orders.internal
            rebill_orders.item
            rebill_orders.linked_shipment
            rebill_orders.marketing
            rebill_orders.payment
            rebill_orders.payment.transaction
            rebill_orders.quote
            rebill_orders.salesforce
            rebill_orders.shipping
            rebill_orders.summary
            rebill_orders.taxes
         */
        public static void Execute()
        {
            Console.WriteLine("--- " + MethodBase.GetCurrentMethod()?.DeclaringType?.Name + " ---");

            try
            {
                List<AutoOrder> autoOrders = new List<AutoOrder>();

                int iteration = 1;
                int offset = 0;
                int limit = 200;
                bool moreRecordsToFetch = true;

                // Create auto order API instance using API key
                AutoOrderApi autoOrderApi = new AutoOrderApi(Constants.ApiKey);

                while (moreRecordsToFetch)
                {
                    Console.WriteLine($"executing iteration {iteration}");

                    List<AutoOrder> chunkOfOrders = GetAutoOrderChunk(autoOrderApi, offset, limit);
                    autoOrders.AddRange(chunkOfOrders);
                    offset = offset + limit;
                    moreRecordsToFetch = chunkOfOrders.Count == limit;
                    iteration++;
                }

                // Display auto orders
                foreach (var autoOrder in autoOrders)
                {
                    Console.WriteLine(autoOrder);
                }

                Console.WriteLine($"Retrieved {autoOrders.Count} auto orders");
            }
            catch (Exception ex)
            {
                Console.WriteLine($"ApiException occurred on iteration");
                Console.WriteLine(ex);
                Environment.Exit(1);
            }
        }

        /// <summary>
        /// Returns a chunk of auto orders based on query parameters
        /// </summary>
        /// <param name="autoOrderApi">The auto order API instance</param>
        /// <param name="offset">Pagination offset</param>
        /// <param name="limit">Maximum number of records to return</param>
        /// <returns>List of matching auto orders</returns>
        public static List<AutoOrder> GetAutoOrderChunk(AutoOrderApi autoOrderApi, int offset, int limit)
        {
            string expand =
                "items,items.future_schedules,original_order,rebill_orders"; // contact us if you're unsure what you need

            /*
             * These are the supported sorting fields:
            auto_order_code
            order_id
            shipping.company
            shipping.first_name
            shipping.last_name
            shipping.city
            shipping.state_region
            shipping.postal_code
            shipping.country_code
            billing.phone
            billing.email
            billing.cc_email
            billing.company
            billing.first_name
            billing.last_name
            billing.city
            billing.state
            billing.postal_code
            billing.country_code
            creation_dts
            payment.payment_dts
            checkout.screen_branding_theme_code
            next_shipment_dts
             */
            
            string sort = "next_shipment_dts";
            AutoOrderQuery query = new AutoOrderQuery();
            query.Email = "support@ultracart.com";
            var apiResponse = autoOrderApi.GetAutoOrdersByQuery(query, limit, offset, sort, expand);

            if (apiResponse.AutoOrders != null)
            {
                return apiResponse.AutoOrders;
            }

            return new List<AutoOrder>();
        }
    }
}
```


### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **autoOrderQuery** | [**AutoOrderQuery**](AutoOrderQuery.md)| Auto order query | 
 **limit** | **int?**| The maximum number of records to return on this one API call. (Maximum 200) | [optional] [default to 100]
 **offset** | **int?**| Pagination of the record set.  Offset is a zero based index. | [optional] [default to 0]
 **sort** | **string**| The sort order of the auto orders.  See Sorting documentation for examples of using multiple values and sorting by ascending and descending. | [optional] 
 **expand** | **string**| The object expansion to perform on the result. | [optional] 

### Return type

[**AutoOrdersResponse**](AutoOrdersResponse.md)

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


## PauseAutoOrder

> AutoOrderResponse PauseAutoOrder (int autoOrderOid, AutoOrder autoOrder, string expand = null)

Pause auto order

Completely pause an auto order 


### Example

```csharp
using com.ultracart.admin.v2.Api;
using com.ultracart.admin.v2.Model;

namespace SdkSample.channel_partner
{
    public class PauseAutoOrder
    {
        /*
         * This is a convenience method created for an UltraCart merchant to pause a large number of auto orders
         * due to an inventory shortage. This is not new functionality and can be accomplished with the normal updateAutoOrder
         * call. It does the following logic to an auto order:
         * for each item in the auto order:
         *    if the item is not paused, pause it, setPause(true)
         * save the changes by calling updateAutoOrder()
         *
         * Some warnings if you choose to use this method.
         * There are no convenience methods to unpause auto orders.
         * There are no convenience methods to query which auto orders are paused.
         * We do not recommend pausing auto orders and the merchant is on their own to manage auto order state if they
         * choose to begin pausing orders. Keep good track of what you're doing.
         *
         */
        public static void Execute()
        {
            AutoOrderApi autoOrderApi = new AutoOrderApi(Constants.ApiKey);

            string expand = "items"; // see https://www.ultracart.com/api/#resource_auto_order.html for list
            int autoOrderOid = 123456789; // get an auto order and update it. There are many ways to retrieve an auto order.
            AutoOrderResponse getResponse = autoOrderApi.GetAutoOrder(autoOrderOid);
            AutoOrder autoOrder = getResponse.AutoOrder;

            AutoOrderResponse pauseResponse = autoOrderApi.PauseAutoOrder(autoOrderOid, autoOrder);
            AutoOrder pausedAutoOrder = pauseResponse.AutoOrder;
            System.Console.WriteLine(pausedAutoOrder);
        }
    }
}
```


### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **autoOrderOid** | **int**| The auto order oid to pause. | 
 **autoOrder** | [**AutoOrder**](AutoOrder.md)| Auto order to pause | 
 **expand** | **string**| The object expansion to perform on the result.  See documentation for examples | [optional] 

### Return type

[**AutoOrderResponse**](AutoOrderResponse.md)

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


## UpdateAutoOrder

> AutoOrderResponse UpdateAutoOrder (int autoOrderOid, AutoOrder autoOrder, string validateOriginalOrder = null, string expand = null)

Update an auto order

Update an auto order on the UltraCart account.  To cancel an auto order, set enabled to false and supply either cancel_reason or canceled_by_user, which records the change as a cancellation and fires the auto order cancel notifications.  Setting enabled to false without either field records a disable. 


### Example

```csharp
using System;
using System.Reflection;
using com.ultracart.admin.v2.Api;
using com.ultracart.admin.v2.Model;

namespace SdkSample.auto_order
{
    public class UpdateAutoOrder
    {
        /*
         *
         * This method allows for updating an auto order.
         * Warning: Take great care editing auto orders.  They are complex.
         * Sometimes you must change the original_order to affect the auto_order.  If you have questions about what fields
         * to update to achieve your desired change, contact UltraCart support.  Better to ask and get it right than to
         * make a bad assumption and corrupt a thousand auto orders.  UltraCart support is ready to assist.
         *
         */
        public static void Execute()
        {
            Console.WriteLine("--- " + MethodBase.GetCurrentMethod()?.DeclaringType?.Name + " ---");
            
            try
            {
                // Create auto order API instance using API key
                AutoOrderApi autoOrderApi = new AutoOrderApi(Constants.ApiKey);
                
                string expand = "items,items.future_schedules,original_order,rebill_orders"; // see https://www.ultracart.com/api/#resource_auto_order.html for list
                int autoOrderOid = 123456789; // get an auto order and update it. There are many ways to retrieve an auto order.
                var apiResponse = autoOrderApi.GetAutoOrder(autoOrderOid);
                AutoOrder autoOrder = apiResponse.AutoOrder;
                string validateOriginalOrder = "No";
                
                // for this example, the customer supplied the wrong postal code when ordering. So to change the postal code for
                // all subsequent auto orders, we change the original order.
                autoOrder.OriginalOrder.Billing.PostalCode = "44233";
                
                var updateResponse = autoOrderApi.UpdateAutoOrder(autoOrderOid, autoOrder, validateOriginalOrder, expand);
                AutoOrder updatedAutoOrder = updateResponse.AutoOrder;
                Console.WriteLine(updatedAutoOrder);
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
 **autoOrderOid** | **int**| The auto order oid to update. | 
 **autoOrder** | [**AutoOrder**](AutoOrder.md)| Auto order to update | 
 **validateOriginalOrder** | **string**| Validate original order before updating | [optional] 
 **expand** | **string**| The object expansion to perform on the result.  See documentation for examples | [optional] 

### Return type

[**AutoOrderResponse**](AutoOrderResponse.md)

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


## UpdateAutoOrderItemAddOns

> AutoOrderResponse UpdateAutoOrderItemAddOns (int autoOrderOid, int autoOrderItemOid, AutoOrderAddonItemsUpdateRequest autoOrderAddOnsUpdateRequest, string expand = null)

Update an auto order item add ons

Update an auto order item add ons.  Returns the auto order based upon expansion 


### Example

```csharp
using System.Collections.Generic;
using com.ultracart.admin.v2.Api;
using com.ultracart.admin.v2.Model;

namespace SdkSample.auto_order
{
    public class UpdateAutoOrderItemAddOns
    {
        /*
         * updateAutoOrderItemAddOns updates the add on items attached to a single item of an auto order.
         * Add ons are additional items that ship along with the auto order item on upcoming rebills.
         * Returns the updated auto order, populated according to the expansion requested.
         *
         * Each add on item (AutoOrderAddonItem) has:
         *   item_id: the merchant item id of the add on item
         *   quantity: how many to include
         *   next_x_orders: how many upcoming rebills the add on is included in
         *   free_shipping: true to ship the add on for free
         *   arbitrary_unit_cost: optional unit cost override
         *   options: optional item options as label/value pairs (AutoOrderAddonItemOption)
         *
         * This changes the auto order.  The SDK docs do not say whether add ons left out of the request are kept,
         * so review the item's current add_ons with getAutoOrder first and send the complete list you want.
         */
        public static void Execute()
        {
            AutoOrderApi autoOrderApi = new AutoOrderApi(Constants.ApiKey);

            string expand = "items"; // see https://www.ultracart.com/api/#resource_auto_order.html for list
            int autoOrderOid = 8864708; // use getAutoOrdersByQuery or getAutoOrder to find the auto_order_oid
            int autoOrderItemOid = 136401110; // the auto_order_item_oid of the item within that auto order

            AutoOrderAddonItem addOnItem = new AutoOrderAddonItem();
            addOnItem.ItemId = "Bone";
            addOnItem.Quantity = 1;
            addOnItem.NextXOrders = 3;
            addOnItem.FreeShipping = false;

            AutoOrderAddonItemsUpdateRequest addOnsRequest = new AutoOrderAddonItemsUpdateRequest();
            addOnsRequest.AddOnItems = new List<AutoOrderAddonItem> { addOnItem };

            AutoOrderResponse apiResponse = autoOrderApi.UpdateAutoOrderItemAddOns(autoOrderOid, autoOrderItemOid, addOnsRequest, expand);
            AutoOrder updatedAutoOrder = apiResponse.AutoOrder;
            System.Console.WriteLine(updatedAutoOrder);
        }
    }
}
```


### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **autoOrderOid** | **int**| The auto order oid to update. | 
 **autoOrderItemOid** | **int**| The auto order item oid to update. | 
 **autoOrderAddOnsUpdateRequest** | [**AutoOrderAddonItemsUpdateRequest**](AutoOrderAddonItemsUpdateRequest.md)| Auto order add ons update request | 
 **expand** | **string**| The object expansion to perform on the result.  See documentation for examples | [optional] 

### Return type

[**AutoOrderResponse**](AutoOrderResponse.md)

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


## UpdateAutoOrderItemFrequency

> AutoOrderResponse UpdateAutoOrderItemFrequency (int autoOrderOid, int autoOrderItemOid, AutoOrderItemFrequencyUpdateRequest autoOrderItemFrequencyUpdateRequest, string expand = null)

Update an auto order item frequency

Update the frequency of an existing auto order item.  Set fire_flow_trigger to true to fire the auto order frequency change flow trigger.  The item's last auto order step must repeat forever.  Returns the auto order based upon expansion 


### Example

```csharp
using com.ultracart.admin.v2.Api;
using com.ultracart.admin.v2.Model;

namespace SdkSample.auto_order
{
    public class UpdateAutoOrderItemFrequency
    {
        /*
         * updateAutoOrderItemFrequency changes the rebill frequency of a single auto order item.
         *
         * frequency: the same values accepted by updateAutoOrder.  Use "Every..." with arbitrary_schedule_days
         *            for a custom number of days (for example every 60 days).
         * fire_flow_trigger: true fires the auto order frequency change flow trigger (StoreFront Communications),
         *            which can send the customer a frequency change email.  It only fires if the frequency changed.
         *
         * The item's auto order schedule must repeat forever (the last step is an item step with no repeat count).
         * Otherwise a 400 is returned.  Sending the current frequency is a no-op and fires nothing.
         */
        public static void Execute()
        {
            AutoOrderApi autoOrderApi = new AutoOrderApi(Constants.ApiKey);

            string expand = "items"; // see https://www.ultracart.com/api/#resource_auto_order.html for list
            int autoOrderOid = 8864708; // use getAutoOrdersByQuery or getAutoOrder to find the auto_order_oid
            int autoOrderItemOid = 136401110; // the auto_order_item_oid of the item within that auto order

            AutoOrderItemFrequencyUpdateRequest frequencyRequest = new AutoOrderItemFrequencyUpdateRequest();
            frequencyRequest.Frequency = AutoOrderItemFrequencyUpdateRequest.FrequencyEnum.Every;
            frequencyRequest.ArbitraryScheduleDays = 60;
            frequencyRequest.FireFlowTrigger = true;

            AutoOrderResponse apiResponse = autoOrderApi.UpdateAutoOrderItemFrequency(autoOrderOid, autoOrderItemOid, frequencyRequest, expand);
            AutoOrder updatedAutoOrder = apiResponse.AutoOrder;
            System.Console.WriteLine(updatedAutoOrder);
        }
    }
}
```


### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **autoOrderOid** | **int**| The auto order oid to update. | 
 **autoOrderItemOid** | **int**| The auto order item oid to update. | 
 **autoOrderItemFrequencyUpdateRequest** | [**AutoOrderItemFrequencyUpdateRequest**](AutoOrderItemFrequencyUpdateRequest.md)| Auto order item frequency update request | 
 **expand** | **string**| The object expansion to perform on the result.  See documentation for examples | [optional] 

### Return type

[**AutoOrderResponse**](AutoOrderResponse.md)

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


## UpdateAutoOrderItemProperties

> AutoOrderResponse UpdateAutoOrderItemProperties (int autoOrderOid, int autoOrderItemOid, AutoOrderPropertiesUpdateRequest autoOrderPropertiesUpdateRequest, string expand = null)

Update an auto order item properties

Update an auto order item properties.  Returns the auto order based upon expansion 


### Example

```csharp
using System.Collections.Generic;
using com.ultracart.admin.v2.Api;
using com.ultracart.admin.v2.Model;

namespace SdkSample.auto_order
{
    public class UpdateAutoOrderItemProperties
    {
        /*
         * updateAutoOrderItemProperties updates the properties (name/value pairs) on a single item of an auto order.
         * Item properties are custom data kept with the auto order item, for example a reference from an
         * external system.  Returns the updated auto order, populated according to the expansion requested.
         *
         * This changes the auto order.  The SDK docs do not say whether properties left out of the request are kept,
         * so review the item's current properties with getAutoOrder first and send the complete list you want.
         */
        public static void Execute()
        {
            AutoOrderApi autoOrderApi = new AutoOrderApi(Constants.ApiKey);

            string expand = "items"; // see https://www.ultracart.com/api/#resource_auto_order.html for list
            int autoOrderOid = 8864708; // use getAutoOrdersByQuery or getAutoOrder to find the auto_order_oid
            int autoOrderItemOid = 136401110; // the auto_order_item_oid of the item within that auto order

            AutoOrderProperty property = new AutoOrderProperty();
            property.Name = "engraving";
            property.Value = "Happy Birthday";

            AutoOrderPropertiesUpdateRequest propertiesRequest = new AutoOrderPropertiesUpdateRequest();
            propertiesRequest.Properties = new List<AutoOrderProperty> { property };

            AutoOrderResponse apiResponse = autoOrderApi.UpdateAutoOrderItemProperties(autoOrderOid, autoOrderItemOid, propertiesRequest, expand);
            AutoOrder updatedAutoOrder = apiResponse.AutoOrder;
            System.Console.WriteLine(updatedAutoOrder);
        }
    }
}
```


### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **autoOrderOid** | **int**| The auto order oid to update. | 
 **autoOrderItemOid** | **int**| The auto order item oid to update. | 
 **autoOrderPropertiesUpdateRequest** | [**AutoOrderPropertiesUpdateRequest**](AutoOrderPropertiesUpdateRequest.md)| Auto order property update request | 
 **expand** | **string**| The object expansion to perform on the result.  See documentation for examples | [optional] 

### Return type

[**AutoOrderResponse**](AutoOrderResponse.md)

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


## UpdateAutoOrderPayment

> AutoOrderRebillResponse UpdateAutoOrderPayment (int autoOrderOid, AutoOrderPaymentUpdateRequest autoOrderPaymentUpdateRequest, string expand = null)

Update the payment information on an auto order

Updates the credit card on the original order behind an auto order, along with any rebills sitting in accounts receivable, and reactivates the auto order.  Card data is accepted as hosted field tokens only. raw card numbers and card verification numbers are rejected.  Set attempt_rebill to true to also attempt the rebill immediately, which runs synchronously and may take some time while the gateway is contacted.  A declined card is reported in the response body rather than as an API error. 


### Example

```csharp
using com.ultracart.admin.v2.Api;
using com.ultracart.admin.v2.Model;

namespace SdkSample.auto_order
{
    public class UpdateAutoOrderPayment
    {
        /*
         * updateAutoOrderPayment updates the credit card on the original order behind an auto order, along with any
         * rebills sitting in accounts receivable, and reactivates the auto order.
         *
         * Card data is accepted as hosted field tokens only.  Raw card numbers and card verification numbers are rejected.
         * Create the tokens with UltraCart Hosted Fields in the customer's browser.  Tokens are valid for two hours.
         *
         *   card_number_token: hosted field token for the credit card number
         *   card_verification_number_token: hosted field token for the CVV.  Required when the order has a vaulted
         *                                   card that must be re-vaulted.
         *   card_expiration_month: 1-12
         *   card_expiration_year: four digit year
         *   card_type: optional.  When the hosted field token carries the card type, the token wins.
         *   attempt_rebill: true to also attempt the rebill immediately.  Defaults to false.
         *
         * WARNING: this changes payment data, and with attempt_rebill=true it also charges the customer.
         * The rebill attempt runs synchronously and may take some time while the gateway is contacted.
         * A declined card is NOT an API error.  Check rebill_attempted, rebill_success, rebill_order_id and
         * failure_reason on the response.
         */
        public static void Execute()
        {
            AutoOrderApi autoOrderApi = new AutoOrderApi(Constants.ApiKey);

            string expand = "items"; // see https://www.ultracart.com/api/#resource_auto_order.html for list
            int autoOrderOid = 8864708; // use getAutoOrdersByQuery or getAutoOrder to find the auto_order_oid

            AutoOrderPaymentUpdateRequest paymentRequest = new AutoOrderPaymentUpdateRequest();
            paymentRequest.CardNumberToken = "replace_with_hosted_fields_card_number_token";
            paymentRequest.CardVerificationNumberToken = "replace_with_hosted_fields_cvv_token";
            paymentRequest.CardExpirationMonth = 12;
            paymentRequest.CardExpirationYear = 2030;
            paymentRequest.CardType = AutoOrderPaymentUpdateRequest.CardTypeEnum.VISA;
            paymentRequest.AttemptRebill = false;

            AutoOrderRebillResponse apiResponse = autoOrderApi.UpdateAutoOrderPayment(autoOrderOid, paymentRequest, expand);

            System.Console.WriteLine("Rebill attempted: " + apiResponse.RebillAttempted);
            if (apiResponse.RebillAttempted == true)
            {
                System.Console.WriteLine("Rebill success: " + apiResponse.RebillSuccess);
                System.Console.WriteLine("Rebill order id: " + apiResponse.RebillOrderId);
                System.Console.WriteLine("Failure reason: " + apiResponse.FailureReason);
            }
            System.Console.WriteLine(apiResponse.AutoOrder);
        }
    }
}
```


### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **autoOrderOid** | **int**| The auto order oid to update payment information on. | 
 **autoOrderPaymentUpdateRequest** | [**AutoOrderPaymentUpdateRequest**](AutoOrderPaymentUpdateRequest.md)| Payment information to place on the auto order | 
 **expand** | **string**| The object expansion to perform on the result.  See documentation for examples | [optional] 

### Return type

[**AutoOrderRebillResponse**](AutoOrderRebillResponse.md)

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


## UpdateAutoOrderProperties

> AutoOrderResponse UpdateAutoOrderProperties (int autoOrderOid, AutoOrderPropertiesUpdateRequest autoOrderPropertiesUpdateRequest, string expand = null)

Update an auto order properties

Update an auto order properties.  Returns the auto order based upon expansion 


### Example

```csharp
using System.Collections.Generic;
using com.ultracart.admin.v2.Api;
using com.ultracart.admin.v2.Model;

namespace SdkSample.auto_order
{
    public class UpdateAutoOrderProperties
    {
        /*
         * updateAutoOrderProperties updates the properties (name/value pairs) on an auto order.
         * Auto order properties are custom data kept with the auto order, for example a reference from an
         * external system.  Returns the updated auto order, populated according to the expansion requested.
         *
         * This changes the auto order.  The SDK docs do not say whether properties left out of the request are kept,
         * so review the current properties with getAutoOrder first and send the complete list you want.
         */
        public static void Execute()
        {
            AutoOrderApi autoOrderApi = new AutoOrderApi(Constants.ApiKey);

            string expand = "properties"; // see https://www.ultracart.com/api/#resource_auto_order.html for list
            int autoOrderOid = 8864708; // use getAutoOrdersByQuery or getAutoOrder to find the auto_order_oid

            AutoOrderProperty property = new AutoOrderProperty();
            property.Name = "crm_customer_id";
            property.Value = "CRM-10001";

            AutoOrderPropertiesUpdateRequest propertiesRequest = new AutoOrderPropertiesUpdateRequest();
            propertiesRequest.Properties = new List<AutoOrderProperty> { property };

            AutoOrderResponse apiResponse = autoOrderApi.UpdateAutoOrderProperties(autoOrderOid, propertiesRequest, expand);
            AutoOrder updatedAutoOrder = apiResponse.AutoOrder;
            System.Console.WriteLine(updatedAutoOrder);
        }
    }
}
```


### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **autoOrderOid** | **int**| The auto order oid to update. | 
 **autoOrderPropertiesUpdateRequest** | [**AutoOrderPropertiesUpdateRequest**](AutoOrderPropertiesUpdateRequest.md)| Auto order property update request | 
 **expand** | **string**| The object expansion to perform on the result.  See documentation for examples | [optional] 

### Return type

[**AutoOrderResponse**](AutoOrderResponse.md)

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


## UpdateAutoOrdersBatch

> AutoOrdersResponse UpdateAutoOrdersBatch (AutoOrdersRequest autoOrdersRequest, string expand = null, bool? placeholders = null, bool? async = null)

Update multiple auto orders

Update multiple auto orders on the UltraCart account.  To cancel an auto order, set enabled to false and supply either cancel_reason or canceled_by_user, which records the change as a cancellation and fires the auto order cancel notifications.  Setting enabled to false without either field records a disable. 


### Example

```csharp
using System;
using System.Collections.Generic;
using System.Reflection;
using com.ultracart.admin.v2.Api;
using com.ultracart.admin.v2.Model;

namespace SdkSample.auto_order
{
    public class UpdateAutoOrdersBatch
    {
        /*
         *
         * This method allows for updating multiple auto orders.
         * Warning: Take great care editing auto orders.  They are complex.
         * Sometimes you must change the original_order to affect the auto_order.  If you have questions about what fields
         * to update to achieve your desired change, contact UltraCart support.  Better to ask and get it right than to
         * make a bad assumption and corrupt a thousand auto orders.  UltraCart support is ready to assist.
         *
         */
        public static void Execute()
        {
            Console.WriteLine("--- " + MethodBase.GetCurrentMethod()?.DeclaringType?.Name + " ---");
            
            try
            {
                // Create auto order API instance using API key
                AutoOrderApi autoOrderApi = new AutoOrderApi(Constants.ApiKey);
                
                // The _async parameter is what it seems.  True if async.
                // The max records allowed depends on the async flag.  Synch max is 20, Asynch max is 100.
                
                bool async = true; // if true, success returns back a 204 No Content. False returns back the updated orders.
                string expand = null; // since we're async, nothing is returned, so we don't care about expansions.
                // If you are doing a synchronous operation, then set your expand appropriately. set getAutoOrders()
                // sample for expansion samples.
                bool placeholders = false; // mostly used for UI, not needed for a pure scripting operation.
                
                List<AutoOrder> autoOrders = new List<AutoOrder>(); // TODO: This should be a list of auto orders that have been updated. See any getAutoOrders method for retrieval.
                AutoOrdersRequest autoOrdersRequest = new AutoOrdersRequest();
                autoOrdersRequest.AutoOrders = autoOrders;
                
                var apiResponse = autoOrderApi.UpdateAutoOrdersBatch(autoOrdersRequest, expand, placeholders, async);
                if (apiResponse != null)
                {
                    // something went wrong if we have a response.
                    Console.WriteLine(apiResponse);
                }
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
 **autoOrdersRequest** | [**AutoOrdersRequest**](AutoOrdersRequest.md)| Auto orders to update (synchronous maximum 20 / asynchronous maximum 100) | 
 **expand** | **string**| The object expansion to perform on the result.  See documentation for examples | [optional] 
 **placeholders** | **bool?**| Whether or not placeholder values should be returned in the result.  Useful for UIs that consume this REST API. | [optional] 
 **async** | **bool?**| True if the operation should be run async.  No result returned | [optional] 

### Return type

[**AutoOrdersResponse**](AutoOrdersResponse.md)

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

