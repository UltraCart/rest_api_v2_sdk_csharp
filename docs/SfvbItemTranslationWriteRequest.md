
# com.ultracart.admin.v2.Model.SfvbItemTranslationWriteRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Field** | **string** | title or extended_description. | [optional] 
**Language** | **string** | The language code, such as CHI, or its two-letter code.  Must be enabled on the storefront. | [optional] 
**MerchantItemId** | **string** | The item by its merchant item id. | [optional] 
**MerchantItemOid** | **int** | The item.  Send this or merchant_item_id, not both. | [optional] 
**Text** | **string** | The hand translation.  An empty string removes the translation in both stores so machine translation fills it again. | [optional] 

[[Back to Model list]](../README.md#documentation-for-models)
[[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)

