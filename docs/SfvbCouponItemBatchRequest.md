
# com.ultracart.admin.v2.Model.SfvbCouponItemBatchRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Coupons** | [**List&lt;SfvbCouponItemBatchRow&gt;**](SfvbCouponItemBatchRow.md) | For a dry run, optionally just these coupons (coupon_oid only), to check a few first.  To apply, exactly the coupons the dry run answered as change, with current_sha256.  Up to 1,000. | [optional] 
**MerchantCodePrefix** | **string** | Every coupon whose code starts with this, matched without regard to case.  At least 2 characters. | [optional] 
**Operations** | [**List&lt;SfvbCouponItemBatchOperation&gt;**](SfvbCouponItemBatchOperation.md) | The changes, applied in order to every coupon.  Up to 50. | [optional] 
**PlanHash** | **string** | To apply, the plan_hash the dry run answered for exactly these coupons and operations. | [optional] 

[[Back to Model list]](../README.md#documentation-for-models)
[[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)

