
# com.ultracart.admin.v2.Model.SfvbCouponItemCheck

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Exact** | **bool** | True when the stored id is exactly the one sent, case included.  A batch with any inexact item cannot be applied. | [optional] 
**Exists** | **bool** | True when an item with this id exists, in any case. | [optional] 
**Item** | **string** | The item id as sent. | [optional] 
**StoredItemId** | **string** | The item id as the item stores it.  Absent when it does not exist. | [optional] 

[[Back to Model list]](../README.md#documentation-for-models)
[[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)

