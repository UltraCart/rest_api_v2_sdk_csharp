
# com.ultracart.admin.v2.Model.SfvbSmartAttributionRecognizedSource

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Channel** | **string** | paid, owned or external affiliate. | [optional] 
**ClickId** | **string** | A click identifier parameter, such as gclid.  Null when this entry is a utm_source value. | [optional] 
**NeedsPaidMedium** | **bool** | True when the source counts only with a utm_medium from paid_mediums. | [optional] 
**Platform** | **string** | The platform it credits, as Smart Attribution names it.  A storefront credits it only once that platform is in its platforms. | [optional] 
**Source** | **string** | A utm_source value, lowercase.  Null when this entry is a click identifier. | [optional] 

[[Back to Model list]](../README.md#documentation-for-models)
[[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)

