
# com.ultracart.admin.v2.Model.SfvbOrderIdentityCheck

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Field** | **string** | Where in the payload, as a dotted path. | [optional] 
**Form** | **string** | hashed (SHA-256) or plain. | [optional] 
**Kind** | **string** | email or phone. | [optional] 
**Leg** | **string** | pixel for the browser pixel payload, capi for the server to server payload. | [optional] 
**MatchesOrder** | **bool** | True when the value is the order&#39;s own email or phone (hashed values are compared with the hash of the order&#39;s), false when it is not, null when the order has no value of that kind. | [optional] 

[[Back to Model list]](../README.md#documentation-for-models)
[[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)

