
# com.ultracart.admin.v2.Model.SfvbItemTranslationBatchRow

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**CurrentSha256** | **string** | The current_sha256 the dry run answered for this row.  Required to apply. | [optional] 
**Field** | **string** | title, extended_description, or the word attribute, a colon and an attribute&#39;s name, for a text or HTML item attribute.  An attribute&#39;s translation shows only where the template renders it with getAttributeValueI18N or getAttributeI18N. | [optional] 
**Language** | **string** | The language code.  To apply, send the code the dry run answered. | [optional] 
**MerchantItemId** | **string** | The item by its merchant item id, for a dry run.  Send this or merchant_item_oid, not both. | [optional] 
**MerchantItemOid** | **int** | The item.  Required to apply; the dry run answers it for a row that named merchant_item_id. | [optional] 
**Text** | **string** | The hand translation.  Must not be empty. | [optional] 

[[Back to Model list]](../README.md#documentation-for-models)
[[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)

