
# com.ultracart.admin.v2.Model.SfvbTransactionalEmailUpdateRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**DeliveryOptions** | [**List&lt;SfvbTransactionalDeliveryOption&gt;**](SfvbTransactionalDeliveryOption.md) | Options to turn on or off, each by name with selected. | [optional] 
**DryRun** | **bool** | True to check the change and show it without writing anything or using an approval. | [optional] 
**SendingDomainUuid** | **string** | A sending domain on this account. | [optional] 
**SendingName** | **string** | The from name. | [optional] 
**SendingUser** | **string** | The part of the from address before the at sign. | [optional] 
**SmsContent** | **string** | The text message, using only this notification&#39;s tokens. | [optional] 
**SmsEnabled** | **bool** | True to send the text message, false to stop.  Turning it on with no number uses the storefront&#39;s SMS number, and with no message saves the stock one. | [optional] 
**SmsPhoneNumber** | **string** | A phone number (E.164) on the account&#39;s Twilio account to send the text from. | [optional] 
**Subject** | **string** | The subject line, 1 to 150 characters. | [optional] 

[[Back to Model list]](../README.md#documentation-for-models)
[[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)

