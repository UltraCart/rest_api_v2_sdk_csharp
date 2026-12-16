
# com.ultracart.admin.v2.Model.SfvbOrderPageViewHistorySummary

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**CapiCount** | **int** | Events with a server to server leg, including errors and skips. | [optional] 
**EntrySource** | **string** | The first utm_source seen, or Direct. | [optional] 
**ErrorCount** | **int** | Events whose server to server send failed. | [optional] 
**EventCount** | **int** | Analytics provider events. | [optional] 
**IdentityMismatchCount** | **int** | Identity values sent that do not match the order. | [optional] 
**PagesViewed** | **int** | Pages viewed, not counting upsell closer rows. | [optional] 
**Platforms** | **List&lt;string&gt;** | The providers with at least one event. | [optional] 
**ReferrerHost** | **string** | The host the session came from, or null for a direct visit. | [optional] 
**SessionSpanSeconds** | **long** | Seconds from the first row to the last. | [optional] 
**SkipCount** | **int** | Events whose server to server send was deliberately skipped. | [optional] 

[[Back to Model list]](../README.md#documentation-for-models)
[[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)

