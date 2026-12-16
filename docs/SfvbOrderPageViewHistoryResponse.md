
# com.ultracart.admin.v2.Model.SfvbOrderPageViewHistoryResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AnalyticsEvents** | [**List&lt;SfvbOrderAnalyticsEvent&gt;**](SfvbOrderAnalyticsEvent.md) | One per platform and event id. | [optional] 
**AnalyticsEventsAvailable** | **bool** | False when analytics provider events are not recorded completely for this session, which is the case for sessions that started before December 1 2026 (America New York time). | [optional] 
**ApprovalExpiresDts** | **string** | When that approval stops covering reads, as an ISO 8601 date and time. | [optional] 
**ApprovalId** | **string** | The approval that covered this read, when pii_included is true. | [optional] 
**CustomerEmail** | **string** | The order&#39;s email.  Only with a customer details approval. | [optional] 
**Hint** | **string** | What to read next, or why something is missing. | [optional] 
**OrderId** | **string** | The order. | [optional] 
**PageViews** | [**List&lt;SfvbOrderPageView&gt;**](SfvbOrderPageView.md) | Pages in time order, then any upsell closer rows. | [optional] 
**PiiIncluded** | **bool** | True when a customer details approval covered this read, so URLs, the referrer, meta data and payloads are exactly as recorded and customer_email is set. | [optional] 
**Referrer** | **string** | The full referring URL.  Only with a customer details approval; summary.referrer_host has the host. | [optional] 
**SessionFound** | **bool** | False when no analytics session could be found for the order, for example an order placed without the storefront&#39;s tracking or one whose session has not been processed yet. | [optional] 
**SessionStartDts** | **string** | When the session started, as an ISO 8601 date and time. | [optional] 
**StorefrontOid** | **int** | The storefront the order belongs to. | [optional] 
**Summary** | [**SfvbOrderPageViewHistorySummary**](SfvbOrderPageViewHistorySummary.md) |  | [optional] 

[[Back to Model list]](../README.md#documentation-for-models)
[[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)

