
# com.ultracart.admin.v2.Model.SfvbCouponItemBatchResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Appliable** | **bool** | False when an item the operations add is missing or not spelled exactly, or no coupon would change. | [optional] 
**Applied** | **bool** | True after an apply. | [optional] 
**Change** | **int** | Coupons that would change, from a dry run. | [optional] 
**Coupons** | [**List&lt;SfvbCouponItemBatchCouponResult&gt;**](SfvbCouponItemBatchCouponResult.md) | One result per coupon, ordered by merchant code. | [optional] 
**DifferentStructure** | **int** | Coupons of another type, or lacking a group the operations name.  Never changed. | [optional] 
**Error** | **int** | Coupons that could not be saved, after an apply. | [optional] 
**Expired** | **int** | Of total, coupons whose expiration date has passed. | [optional] 
**Invalid** | **int** | Coupons the operations would leave invalid, such as an empty group. | [optional] 
**ItemsCheck** | [**List&lt;SfvbCouponItemCheck&gt;**](SfvbCouponItemCheck.md) | Each item the operations add, checked against the items on this account. | [optional] 
**MissingItems** | **int** | Coupons where an item to replace or remove is not in its group.  Never changed. | [optional] 
**NotStarted** | **int** | Of total, coupons whose start date is ahead. | [optional] 
**PlanHash** | **string** | The hash of the change coupons with their current_sha256 and the operations.  Apply exactly those coupons with this hash. | [optional] 
**Stale** | **int** | Coupons changed since the dry run, so not written. | [optional] 
**Total** | **int** | Coupons whose code starts with the prefix, whatever their dates, or the coupons an apply sent. | [optional] 
**Unchanged** | **int** | Coupons already as the operations leave them. | [optional] 
**Updated** | **int** | Coupons written, after an apply. | [optional] 
**Warnings** | **List&lt;string&gt;** | What a write would also change, such as auto order rebills. | [optional] 

[[Back to Model list]](../README.md#documentation-for-models)
[[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)

