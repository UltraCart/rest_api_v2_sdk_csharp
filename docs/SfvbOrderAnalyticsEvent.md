
# com.ultracart.admin.v2.Model.SfvbOrderAnalyticsEvent

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**CapiPayload** | **string** | The server to server payload as JSON.  Identity data is masked unless customer details are approved, when it is exactly as sent. | [optional] 
**CapiResponse** | **string** | The provider&#39;s response to the server to server send.  Null when skipped. | [optional] 
**CapiStatus** | **string** | The server to server leg&#39;s status, SENT, DEDUPED, ERROR or SKIPPED, or null when there was none.  DEDUPED is healthy, the provider merged it with the pixel. | [optional] 
**ContentIds** | **string** | The content or product ids, as a JSON array. | [optional] 
**Currency** | **string** | The currency of value. | [optional] 
**EventDts** | **string** | When the first leg was recorded, as an ISO 8601 date and time. | [optional] 
**EventId** | **string** | The correlation id shared by the two legs.  A purchase uses the order id. | [optional] 
**EventName** | **string** | The provider&#39;s event name, such as Purchase or AddToCart. | [optional] 
**IdentityChecks** | [**List&lt;SfvbOrderIdentityCheck&gt;**](SfvbOrderIdentityCheck.md) | Each email or phone value either leg sent, and whether it matches the order. | [optional] 
**NumItems** | **string** | The number of items, when the payload has it. | [optional] 
**PixelFired** | **bool** | True when the browser pixel leg was recorded. | [optional] 
**PixelPayload** | **string** | The browser pixel payload as JSON.  Identity data is masked, and UltraCart&#39;s own underscore keys are dropped, unless customer details are approved, when it is exactly as recorded. | [optional] 
**Platform** | **string** | The provider, such as Facebook, GA4, TikTok, Pinterest, BingAds, Klaviyo, Northbeam, TagManager, Iterable, Converge or Snapchat. | [optional] 
**SkipReason** | **string** | Why the server to server send was deliberately not made, when capi_status is SKIPPED. | [optional] 
**Url** | **string** | The page the event was sent from, without its query string. | [optional] 
**Value** | **string** | The event value, read the same way for every provider. | [optional] 

[[Back to Model list]](../README.md#documentation-for-models)
[[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)

