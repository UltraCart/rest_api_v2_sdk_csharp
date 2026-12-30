
# com.ultracart.admin.v2.Model.SfvbCoupon

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Coupon** | [**Coupon**](Coupon.md) |  | [optional] 
**HashSha256** | **string** | The hash of the coupon as stored now.  Send it back with an update or delete; a coupon changed since is refused with version_conflict. | [optional] 
**Warnings** | **List&lt;string&gt;** | What to know before changing this coupon, such as that auto order rebills apply it as it is at the time of the rebill. | [optional] 

[[Back to Model list]](../README.md#documentation-for-models)
[[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)

