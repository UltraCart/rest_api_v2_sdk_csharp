
# com.ultracart.admin.v2.Model.SfvbCouponItemBatchCouponResult

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**After** | [**List&lt;SfvbCouponItemGroup&gt;**](SfvbCouponItemGroup.md) | The discount groups after this batch, or as they would be. | [optional] 
**Before** | [**List&lt;SfvbCouponItemGroup&gt;**](SfvbCouponItemGroup.md) | The coupon&#39;s discount groups before this batch. | [optional] 
**CouponOid** | **int** | The coupon. | [optional] 
**CouponType** | **string** | The coupon&#39;s type. | [optional] 
**CurrentSha256** | **string** | The hash of the coupon before this batch.  Send it back to apply. | [optional] 
**Expired** | **bool** | True when the coupon&#39;s expiration date has passed.  A batch still changes it. | [optional] 
**MerchantCode** | **string** | The coupon&#39;s code. | [optional] 
**Message** | **string** | Why a coupon is missing_items, different_structure, invalid, stale or error. | [optional] 
**NotStarted** | **bool** | True when the coupon&#39;s start date is still ahead.  A batch still changes it. | [optional] 
**Result** | **string** | change or unchanged from a dry run, updated after an apply, different_structure (not a multiple amounts off items coupon, or it lacks a group the operations name), missing_items (an item to replace or remove is not in its group), invalid, stale (changed since the dry run, so not written), or error. | [optional] 

[[Back to Model list]](../README.md#documentation-for-models)
[[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)

