
# com.ultracart.admin.v2.Model.SfvbOrderPageView

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Host** | **string** | The host name of the page.  Null on an upsell_closer row. | [optional] 
**Kind** | **string** | page, checkout, receipt or upsell_closer.  An upsell_closer row is the abandoned cart closer turning the cart into this order (or failing to), not a page. | [optional] 
**MetaData** | [**List&lt;SfvbOrderPageViewParam&gt;**](SfvbOrderPageViewParam.md) | Meta data recorded with the page view, or the upsell closer&#39;s payment, route and error. | [optional] 
**Params** | [**List&lt;SfvbOrderPageViewParam&gt;**](SfvbOrderPageViewParam.md) | The query string parameters.  Sign in and cart tokens are always hidden. | [optional] 
**Path** | **string** | The path of the page, without the query string.  On an upsell_closer row, what the closer did. | [optional] 
**TimeOnPageSeconds** | **int** | Seconds on the page, when the browser reported it. | [optional] 
**Url** | **string** | The whole URL as recorded, with its query string.  Only with a customer details approval; null otherwise. | [optional] 
**ViewDts** | **string** | When, as an ISO 8601 date and time. | [optional] 

[[Back to Model list]](../README.md#documentation-for-models)
[[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)

