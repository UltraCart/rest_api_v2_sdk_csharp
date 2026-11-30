
# com.ultracart.admin.v2.Model.SfvbItemTranslationsResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Fields** | [**List&lt;SfvbItemTranslationField&gt;**](SfvbItemTranslationField.md) | title, then extended_description. | [optional] 
**HashSha256** | **string** | Over the English and every enabled language of both fields, even when one language was asked for.  Send it as If-Match to change a translation. | [optional] 
**Languages** | **List&lt;string&gt;** | The languages reported - the storefront&#39;s enabled languages other than English, or the one asked for. | [optional] 
**MerchantItemId** | **string** | The item&#39;s merchant item id. | [optional] 
**MerchantItemOid** | **int** | The item. | [optional] 

[[Back to Model list]](../README.md#documentation-for-models)
[[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)

